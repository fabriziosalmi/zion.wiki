# Observability

_As of v0.7.5._

Zion exposes a lock-free Prometheus exporter, structured access/audit logging, optional OTLP trace export, and a ready-to-import Grafana dashboard. This page is the operator's map: the endpoints, the complete metric inventory, the access-log schema, and where the dashboards live. Canonical references: [Metrics & health endpoints](https://fabriziosalmi.github.io/zion/deploy/observability) (operator how-to) and [Observability internals](https://fabriziosalmi.github.io/zion/guide/observability) (tracing, exemplars, audit chain). Alert thresholds and response procedures are in the [[Operations-Runbook]].

## Endpoints

Built-in endpoints bypass routing and upstream forwarding:

| Endpoint | Response | Access |
|---|---|---|
| `GET /healthz` | `200 ok` (liveness) | public |
| `GET /readyz` | `200 ready` (readiness) | public |
| `GET /metrics` | Prometheus text format | internal IPs only (`403` otherwise) |
| `GET /_zion/snapshot.json` | JSON metrics + quantiles + platform (feeds `zion top`) | internal IPs only |
| `POST /_zion/cache/purge` | `{"purged":N,"scope":...}`; `?prefix=/path` scopes it | internal IPs only, POST-only |

`/healthz` and `/readyz` are handled before routing and upstream forwarding, so they respond without touching any backend — but they sit behind the per-IP rate limiter (deliberately, so probe floods can't bypass DDoS protection).

`/metrics` serves classic Prometheus exposition (`text/plain; version=0.0.4`) by default and upgrades to OpenMetrics when the scraper sends `Accept: application/openmetrics-text` — in OpenMetrics output the histogram buckets carry trace-ID exemplars linking to the latest slow request. The render is cached for one second, so scraping never touches the hot path.

## Metric reference

The authoritative inventory, extracted from the exporter `HELP` lines in [`src/metrics.rs`](https://github.com/fabriziosalmi/zion/blob/master/src/metrics.rs) and [`src/observability.rs`](https://github.com/fabriziosalmi/zion/blob/master/src/observability.rs). All counters are lock-free atomic `u64`. Every series is always emitted (a flat `0` when its feature is off) so one dashboard works across builds — the single exception is `zion_sovereign_classifications_total`, which is absent (not zero) without `--features geo-ita`/`geo-eu`. See [[Feature-Flags]] for the build matrix.

| Metric | Type | Labels | Description (exporter HELP) |
|---|---|---|---|
| `zion_requests_total` | counter | — | Total HTTP requests processed. |
| `zion_config_generation` | counter | — | Successful zion.toml hot-reloads since process start. |
| `zion_requests_by_status` | counter | `class="2xx"/"4xx"/"5xx"` | Requests by status class. |
| `zion_waf_denied` | counter | — | Requests denied by WAF. |
| `zion_waf_shadow_would_block` | counter | — | Requests the WAF would have denied if shadow mode were off. |
| `zion_rate_limited` | counter | — | Requests denied by rate limiter. |
| `zion_cache_hits` | counter | — | Cache hits (served from RAM). |
| `zion_cache_misses` | counter | — | Cache misses (fetched from upstream). |
| `zion_cache_revalidations` | counter | — | Stale entries revalidated to a 304 (served from cache, body not re-downloaded). |
| `zion_websocket_upgrades` | counter | — | WebSocket upgrades completed. |
| `zion_connections_total` | counter | — | Total TLS connections accepted. |
| `zion_tls_fp_known` | counter | — | JA4 fingerprints matching an allowlist entry (shadow or allowlist mode). |
| `zion_tls_fp_unknown` | counter | — | JA4 fingerprints not on the allowlist (shadow or allowlist mode). |
| `zion_tls_fp_rejected` | counter | — | Connections closed before the handshake by the JA4 allowlist gate. |
| `zion_tls_fp_banned_hits` | counter | — | Rejections served by the JA4 ban fast path (already-banned fingerprint). |
| `zion_tls_fp_rate_limited` | counter | — | Connections over a per-fingerprint rate_limit_cps (dropped in allowlist mode, observed in shadow). |
| `zion_tls_fp_route_denied` | counter | — | Requests outside an allowlisted fingerprint's allowed_routes (403 in allowlist mode, observed in shadow). |
| `zion_tls_handshake_errors` | counter | — | Failed TLS handshakes. |
| `zion_connections_rejected_per_ip` | counter | — | Connections closed at accept for exceeding max_connections_per_ip. |
| `zion_enforcement_denied_total` | counter | `reason="class"/"mesh_score"` | Requests denied (403) by tag-driven enforcement. |
| `zion_tarpit_active` | gauge | — | Connections currently held by the L7 tarpit before their 403. |
| `zion_tarpit_total` | counter | — | Total requests held by the L7 tarpit before rejection. |
| `zion_tarpit_shed_total` | counter | — | Flagged requests shed to an immediate 403 at the tarpit ceiling. |
| `zion_tarpit_held_ms_total` | counter | — | Cumulative milliseconds connections were held by the tarpit. |
| `zion_active_connections` | gauge | — | Currently active TLS connections. |
| `zion_process_resident_memory_bytes` | gauge | — | Resident set size of the Zion process in bytes (Linux /proc/self/status VmRSS; 0 elsewhere). |
| `zion_process_open_fds` | gauge | — | Open file descriptors held by the Zion process (Linux /proc/self/fd; 0 elsewhere). |
| `zion_mesh_claims_emitted_total` | counter | — | Mesh claims published from this node. |
| `zion_mesh_claims_received_total` | counter | — | Mesh claims received and merged into local state. |
| `zion_mesh_claims_dropped_total` | counter | `reason="signature"/"replay"/"rate"/"other"` | Inbound mesh envelopes rejected, by reason. |
| `zion_mesh_score_lookups_total` | counter | — | Dispatcher hits that found a mesh score for the client IP. |
| `zion_mesh_gossip_bytes_in_total` | counter | — | Total bytes received on the gossip socket. |
| `zion_mesh_gossip_bytes_out_total` | counter | — | Total bytes sent on the gossip socket. |
| `zion_acme_renewals_total` | counter | — | Certificates successfully issued or renewed via ACME. |
| `zion_acme_renewal_failures_total` | counter | — | ACME renewal attempts that failed. |
| `zion_request_duration_seconds` | histogram | `le` | Total request duration (client -> response sent). |
| `zion_upstream_duration_seconds` | histogram | `le` | Time spent waiting for upstream response. |
| `zion_tls_handshake_duration_seconds` | histogram | `le` | TLS handshake duration. |
| `zion_panics_total` | counter | — | Total worker panics caught by the panic hook. |
| `zion_audit_events_total` | counter | — | Total audit-log events emitted (signed + chained). |
| `zion_audit_events_dropped_total` | counter | — | Audit events dropped: queue full (back-pressure) OR the writer task has terminally exited (write failure). A sustained non-zero rate with low traffic indicates a dead writer, not back-pressure. |
| `zion_traces_emitted_total` | counter | — | Total request spans emitted (one per request). |
| `zion_traces_invalid_total` | counter | — | Inbound traceparent headers rejected as malformed. |
| `zion_admin_rejects_total` | counter | — | Admin API config pushes rejected (invalid TOML / failed validation). |
| `zion_sovereign_classifications_total` | counter | `class="…"` | Per-class IP classifications since process start. *(only with `--features geo-ita`/`geo-eu`)* |

Histograms emit `_bucket{le="…"}`, `_sum`, and `_count` series; query with `histogram_quantile()`. The `zion_tls_fp_*` family belongs to the JA4 gate — interpretation and tuning are covered in [[JA4-Zero-Trust-Gate]]. The two `zion_process_*` gauges are Linux-only (`0` on macOS/Windows) and are sampled from `/proc/self` once per scrape; `zion doctor` warns if a hardened container runtime masks `/proc`.

## Scraping

```yaml
scrape_configs:
  - job_name: zion
    static_configs:
      - targets: ['zion-host:443']
    scheme: https
    tls_config:
      insecure_skip_verify: true  # if using self-signed certs
```

Starter queries (the full PromQL set, including leak-slope and alert expressions, is in the [deploy guide](https://fabriziosalmi.github.io/zion/deploy/observability)):

```text
rate(zion_requests_total[5m])                                  # request rate
rate(zion_requests_by_status{class="5xx"}[5m])                 # error rate
zion_cache_hits / (zion_cache_hits + zion_cache_misses)        # cache hit ratio
rate(zion_panics_total[5m])                                    # must stay flat 0
rate(zion_audit_events_dropped_total[5m])                      # alert on any drop
```

## Logs

Log output follows `[server] log_format`: `text` (default, pretty, ANSI on a TTY) or `json` (one object per line, wire-compatible with Loki / ELK / Datadog). Trace-level filtering follows `RUST_LOG` (default `zion=info,warn`).

### Access log

Every successful request emits one structured `tracing::info!` event under the `access` target:

| Field | Type | Notes |
|---|---|---|
| `status` | u16 | HTTP response status. |
| `latency_us` | u64 | Total request duration (client → response sent), in µs. |
| `method` | str | HTTP method. |
| `path` | str | URI path, query string redacted via `[redact.query_params]`. |
| `remote_ip` | str | TCP peer IP (before XFF resolution). |
| `headers` | json | Configured headers, redacted per `[redact.headers]`. Empty when `[access_log] include_headers` is empty (default). |
| `mtls_fp` | str | `X-Client-Cert-Fingerprint` value (SHA-256 hex), when present and `[access_log] mtls_fingerprint = true`. |

```toml
[access_log]
include_headers  = ["user-agent", "host", "x-forwarded-for"]
mtls_fingerprint = true          # default

[redact]
headers      = ["authorization", "cookie", "x-api-key"]
query_params = ["token", "api_key", "session"]
```

Budget roughly ~120 B/line with defaults, ~500 B/line with 5 headers included — size your log shipper accordingly. When any header is configured (or `mtls_fingerprint = true`) and `[audit] enabled = true`, each line is mirrored as a signed `request_completed` audit event. The tamper-evident audit log itself (HMAC-SHA256 chain, rotation, verification) is a security control — see [[Security]] and the [internals guide](https://fabriziosalmi.github.io/zion/guide/observability). Every HTTPS response also carries an `X-Request-ID` header (echoed if supplied, generated otherwise, forwarded upstream) for cross-system correlation.

## OTLP trace export (`--features otel`)

Distributed tracing is always on internally (W3C `traceparent` parsed, propagated, and attached to histogram exemplars). Shipping spans to a collector is the only part behind a build flag, because it pulls in tonic + prost:

```bash
cargo build --release --features otel
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo.observability.svc:4317 \
    ZION_CONFIG=zion.toml ./target/release/zion
```

Spans export over OTLP gRPC with resource attributes `service.name=zion` and `service.version` (compile-time crate version). No batching knobs are exposed yet; the SDK default (5-second batch, 512-span queue) applies.

## Grafana dashboard

The repo ships an importable fleet dashboard at [`deploy/grafana/zion-overview.json`](https://github.com/fabriziosalmi/zion/blob/master/deploy/grafana/zion-overview.json) — golden signals, security, TLS/upstream, a leak-watch row (RSS slope + open FDs), protocols and tarpit detail, the AIMP mesh, and reliability internals. Every metric `/metrics` exposes has a panel.

Import: Grafana → Dashboards → Import → upload the JSON → pick your Prometheus data source. Details in [`deploy/grafana/README.md`](https://github.com/fabriziosalmi/zion/blob/master/deploy/grafana/README.md).

For a terminal-native view, `zion top` renders the same numbers live from `/_zion/snapshot.json` — see the [CLI guide](https://fabriziosalmi.github.io/zion/guide/cli).

## See also

- [[Operations-Runbook]] — what to do when these metrics go red
- [[JA4-Zero-Trust-Gate]] — the `zion_tls_fp_*` family in context
- [[Feature-Flags]] — which build flavors emit which series
- [[Configuration-Cookbook]] — `[access_log]`, `[redact]`, `[audit]` recipes
