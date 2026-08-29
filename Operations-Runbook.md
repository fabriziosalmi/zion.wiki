# Operations Runbook
_As of v0.7.5._

Day-2 operations: how config changes land on a running Zion, how to drive it programmatically, what the health surface looks like, and what to do when a config refuses to load. Metrics and dashboards live on [[Observability]].

## Hot-reload: how a change lands

Zion watches its config file (the path in `ZION_CONFIG`, default `zion.toml`) and the certificate files referenced by `[tls]`. An edit-and-save is the whole deploy: re-parse → re-validate → atomic swap, without a restart and without dropping in-flight connections. A 2-second debounce collapses editor write/rename bursts into one reload. There is no SIGHUP.

Two invariants worth memorizing:

- **An invalid config never goes live.** Every reload runs the full validation pipeline; on any failure the reload is rejected with a structured warning and the previous snapshot keeps serving (`src/reload.rs`: "Zion never serves traffic against an invalid config").
- **Requests are snapshot-consistent.** Each request takes one config snapshot at the start of the pipeline and keeps it to the end. A mid-flight swap never changes a request's routing, WAF, or upstream selection; the next request sees the new config. WebSockets keep their upgrade-time snapshot for the whole session.

### What reloads, what does not

| Hot-reloads (file edit or admin push) | Requires restart |
|---|---|
| All `[[route]]` entries (paths, upstream, mode, `internal_only`, `csp`, `cors`, profile bindings) | `[server.log_format]` (read once at startup) |
| `[upstream.*]` URLs, adding/removing upstreams | `[tls]` cert/key **paths** in `zion.toml` (contents hot-reload; a new path needs a restart) |
| `[waf_profile.*]`, `[cache_profile.*]`, `[auth_profile.*]` | `[tls.acme]` (renewal task is spawned at boot) |
| `[server.rate_limit_rps]`, `[server.rate_limit_window_secs]`, `max_connections_per_ip` | HTTP/3 config-side QUIC settings (`--features http3`) |
| `[server.trusted_proxies]`, `[server.xff_mode]` | HTTPS listener rebind under `--features io-uring-accept` |
| `[server.listen_http]` / `[server.listen_https]` (rebind; bind failure keeps the existing listener) | Build-time toggles (cargo features, allocator) |

Certificate **file contents** are watched independently: touching `tls.cert_path` / `tls.key_path` (or any `tls.sni[*]` pair) rebuilds and atomic-swaps the TLS acceptor. If a reload changes the cert/key *path*, Zion logs a WARN ("restart required for the TLS watcher to use the new path") — the watcher still points at the boot-time paths.

Full contract, listener-rebind caveats, and state that survives reloads: [deploy/hot-reload](https://fabriziosalmi.github.io/zion/deploy/hot-reload).

### Did my edit land?

A rejected reload does **not** bump the config generation; only successful swaps do.

```bash
curl -s http://127.0.0.1:80/_zion/snapshot.json | jq .config_generation
# save the edit, wait ~3 s (2 s debounce + buffer), read again:
# incremented = accepted; unchanged = check the daemon log for "reload REJECTED"
```

```text
config_watcher: reload OK (gen 4 → 5)
config_watcher: reload REJECTED (route '/api/{*rest}' references unknown
  upstream 'apii'), keeping previous snapshot
```

The same counter is exported as `zion_config_generation` on `/metrics` — see [[Observability]].

## Admin API

The programmatic counterpart to the file watcher: same validation, same atomic swap, different trigger, plus a synchronous acknowledgement. **Off by default** — no `[admin]` block, no listener. It runs on a dedicated loopback-by-default listener, separate from the public `:443`.

```toml
[admin]
listen = "127.0.0.1:9180"   # default
auth = "internal-ip"        # default; or "mtls" (requires tls.client_ca_path)
rate_limit_rps = 10         # default, global fixed window; over limit → 429
```

| Method | Path | Effect |
|---|---|---|
| `GET` | `/admin/config` | Live runtime snapshot (same JSON as `/_zion/snapshot.json`). Read-only. |
| `POST` | `/admin/config` | Push a **complete** `zion.toml` body (TOML, 1 MiB cap). Validate → swap → return `{"generation":N}`. |
| `POST` | `/admin/reload` | Re-read `zion.toml` from disk, skipping the watcher's 2 s debounce. |

A rejected push returns `400` with the validator diagnostic in the body, swaps nothing, and increments `zion_admin_rejects_total` — alert on that metric climbing: it means a deploy pipeline is pushing configs the daemon won't accept. With `internal-ip` auth the TCP **peer** must be a loopback/private IP; forwarded headers are deliberately not trusted. Use `auth = "mtls"` to expose the listener across the network. Details and auditing: [deploy/admin-api](https://fabriziosalmi.github.io/zion/deploy/admin-api).

## Health endpoints

| Endpoint | Response | Access |
|---|---|---|
| `GET /healthz` | `200 ok` | public — liveness |
| `GET /readyz` | `200 ready` | public — readiness |
| `GET /metrics` | Prometheus text format | internal IPs only (`403` otherwise) |
| `GET /_zion/snapshot.json` | JSON (generation, metrics, platform) | internal IPs only |

`/healthz` and `/readyz` are answered on the inline fast-path, before routing, and are not affected by config state. Metric reference: [[Observability]].

## Boot refusals: reading the validator

At boot (and on every reload) the validator collects all problems and refuses with one message per finding:

```text
config validation failed (/etc/zion/zion.toml):
  - route '/api/{*rest}' references unknown upstream 'apii'
  - tls.cert_path '/etc/ssl/zion/server.crt' does not exist
```

Real messages from `src/config.rs` and what they mean:

| Message | Meaning |
|---|---|
| `` [tls.fingerprint] mode = "allowlist" with on_unknown = "drop" and an empty `allowed` list would drop EVERY connection. Add allowed entries, set on_unknown = "log_only", or use mode = "shadow". `` | The JA4 gate ([[JA4-Zero-Trust-Gate]]) refuses to boot into a total outage: an allowlist that drops unknowns but allows nobody denies all traffic. |
| `route '<path>' references unknown upstream '<name>'` | Reference-integrity failure — the route names an upstream that no `[upstream.*]` / `[upstreams]` entry defines. The same check covers `waf_profile`, `cache_profile`, and `auth_profile` references. |
| `tls.cert_path '<path>' does not exist` | Deploy-time file check: cert/key files referenced by `[tls]` (and each `tls.sni[*]`) must exist on disk. Common in containers when the secret mount is missing. |
| `no [[route]] defined — at least one route is required` | An empty routing table is refused rather than silently serving 404s. |
| `admin.auth = "mtls" requires tls.client_ca_path (the CA that signs admin client certs)` | mTLS admin auth needs a CA to verify client certs against. |

Parse-level failures use the prefixes `Cannot read <path>` (I/O) and `Invalid TOML in <path>` (syntax).

## When a config PR refuses to load

1. **Check the generation counter** (`/_zion/snapshot.json` or `zion_config_generation` on `/metrics`). Unchanged after the deploy means the reload was rejected — traffic is still on the previous snapshot, so there is no outage, only a stuck rollout.
2. **Read the daemon log** (stderr) for the `reload REJECTED (...)` line — it contains the exact validator message from the table above.
3. **Reproduce locally** with `zion doctor`: it parses and validates the config, probes upstream reachability, and warns on weak posture without serving ([guide/cli](https://fabriziosalmi.github.io/zion/guide/cli)).
4. **Push through the admin API** to get the diagnostic synchronously: `curl -sX POST --data-binary @zion.toml localhost:9180/admin/config` returns the error in the `400` body.
5. Remember the deploy-time file checks: a config that validates in CI (where cert paths do not resolve) can still be refused on the host. `zion suggest` and `zion import` self-validate their output against the schema, but placeholder `[tls]` paths must exist before the daemon accepts it — see [[Migration-Guide]].

## Verifying the container image

Release images at `ghcr.io/fabriziosalmi/zion` are signed keyless with cosign and carry SLSA provenance and a CycloneDX SBOM attestation. Pin to the digest, then verify the signature was produced by the canonical release workflow:

```bash
IMAGE=ghcr.io/fabriziosalmi/zion:v0.7.5
DIGEST=$(crane digest "$IMAGE")

cosign verify "${IMAGE}@${DIGEST}" \
    --certificate-identity-regexp "^https://github.com/fabriziosalmi/zion/\\.github/workflows/release\\.yml@refs/tags/v" \
    --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

The same identity regexp is the value to plug into a sigstore-policy-controller or Kyverno `ClusterImagePolicy` for admission-time enforcement. Provenance and SBOM attestation verification, binary-release verification (`gh attestation verify`), and reproducible-build steps: [security/supply-chain](https://fabriziosalmi.github.io/zion/security/supply-chain). Security posture overall: [[Security]].

## See also

- [[Observability]] — metrics reference, `zion top`, alerting on reload health
- [[Configuration-Cookbook]] — the config keys behind everything above
- [[Feature-Flags]] — which behaviors exist only in specific build flavors
- Canonical docs: [deploy/hot-reload](https://fabriziosalmi.github.io/zion/deploy/hot-reload), [deploy/admin-api](https://fabriziosalmi.github.io/zion/deploy/admin-api), [deploy/observability](https://fabriziosalmi.github.io/zion/deploy/observability)
