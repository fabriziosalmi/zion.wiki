# Configuration Cookbook
_As of v0.7.5._

Copy-paste recipes for `zion.toml`. The daemon reads the path in `ZION_CONFIG` (default `./zion.toml`), validates it at startup with actionable errors, and hot-reloads both the config file and the certificate files it references — an invalid edit is rejected and the previous snapshot keeps serving ([hot-reload contract](https://fabriziosalmi.github.io/zion/deploy/hot-reload)). The shipped [`zion.example.toml`](https://github.com/fabriziosalmi/zion/blob/master/zion.example.toml) is the annotated companion to these recipes; the full key reference lives in the [config docs](https://fabriziosalmi.github.io/zion/config/index).

Recipes after the first show only the sections they add. They assume the `[server]` and `[tls]` base from the minimal recipe. For first-time setup, see [[Quick-Start]]; converting an existing nginx/Caddy/Traefik config is covered in [[Migration-Guide]].

## Minimal reverse proxy

The smallest deployable config: two listeners, one certificate, one named upstream, a WAF-protected API route and a catch-all. At least one `[[route]]` is required, and every route must reference an upstream that exists (validated at boot).

```toml
[server]
listen_http = "0.0.0.0:80"
listen_https = "0.0.0.0:443"

[tls]
cert_path = "/etc/ssl/zion/tls.crt"
key_path = "/etc/ssl/zion/tls.key"
# Defaults: hot_reload = true, min_version = "1.3", alpn = ["h2", "http/1.1"]

[upstream.backend]
url = "http://127.0.0.1:8000"
connect_timeout_ms = 3000   # default
keepalive = 64              # default

[waf_profile.strict]
mode = "balanced"

[[route]]
path = "/api/{*rest}"
upstream = "backend"
waf_profile = "strict"

[[route]]
path = "/{*rest}"
upstream = "backend"
```

```bash
ZION_CONFIG=/etc/zion/zion.toml zion
```

## Host-based routing (virtual hosting)

Bind a route to one or more `hosts` to serve different backends for different domains on the same listener. Entries must be canonical bare hostnames (no scheme, port, path, or trailing dot); only leading-label wildcards (`*.example.com`) are supported. A route without `hosts` is shared — it matches every host and acts as the fallback layer. Details: [routing docs](https://fabriziosalmi.github.io/zion/config/routing).

```toml
[[route]]
path = "/{*rest}"
hosts = ["api.example.com"]
upstream = "api"

[[route]]
path = "/{*rest}"
hosts = ["app.example.com", "*.example.com"]
upstream = "frontend"

# Shared fallback: no `hosts`, reachable on every domain
[[route]]
path = "/{*rest}"
upstream = "frontend"
```

`hosts` selects the backend from the decrypted request; it is independent of `[[tls.sni]]`, which selects the certificate during the handshake.

## Static file serving

`mode = "static"` serves files from disk under `serve_dir` — no upstream, GET/HEAD only, hardened against path traversal. It emits `ETag` + `Last-Modified` (with `304 Not Modified` support) and serves byte-range requests. `spa_fallback = true` serves `index.html` for unmatched paths; `precompressed = true` serves `.br`/`.gz` sidecars when `Accept-Encoding` allows (Brotli preferred, with `Vary: Accept-Encoding`).

```toml
[[route]]
path = "/{*rest}"
mode = "static"
serve_dir = "/var/www/app/dist"
spa_fallback = true      # single-page apps: unmatched path -> index.html
precompressed = true     # serve prebuilt .br/.gz sidecars

[[route]]
path = "/api/{*rest}"
upstream = "backend"
waf_profile = "strict"
```

## Per-route WAF profile

Define named `[waf_profile.*]` blocks once, assign them per route. `mode = "balanced"` (default) is high-precision; `"aggressive"` adds broad-substring patterns and belongs on admin/internal routes only. Defaults per profile: `max_body_mb = 10`, `max_depth = 10`, `max_string_len = 1048576`, `deny_unknown_content_types = true`, `allowed_content_types = ["application/json", "multipart/form-data"]`, `entropy_check = true`, `entropy_threshold = 6.5`. Full gate-by-gate reference: [WAF docs](https://fabriziosalmi.github.io/zion/config/waf).

```toml
[waf_profile.strict]
mode = "balanced"

[waf_profile.upload]
mode = "balanced"
max_body_mb = 500
allowed_content_types = ["multipart/form-data", "application/octet-stream"]
entropy_check = false    # binary uploads are high-entropy by nature

[[route]]
path = "/api/v1/backups"
upstream = "backend"
waf_profile = "upload"

[[route]]
path = "/api/{*rest}"
upstream = "backend"
waf_profile = "strict"
waf_shadow = true    # log + count would-be denials, never block (migration aid)
```

`waf_shadow = true` runs the profile against real traffic without blocking; would-be denials are counted in the `zion_waf_shadow_would_block` metric — watch it for a few days before removing the flag. See [[Observability]] for the metric surface.

## Rate limiting and per-IP connection cap

Two independent knobs in `[server]`. `rate_limit_rps` caps request frequency per IP (over-limit requests get `429 Too Many Requests`); `max_connections_per_ip` caps concurrently held sockets per IP, enforced at accept before the TLS handshake — the resource a slow multi-connection flood actually drains.

```toml
[server]
listen_http = "0.0.0.0:80"
listen_https = "0.0.0.0:443"
rate_limit_rps = 100            # default 0 = disabled
rate_limit_window_secs = 1      # default
max_connections_per_ip = 256    # see tri-state below
```

| `max_connections_per_ip` | Behavior |
|---|---|
| omitted | AUTO: ~1/8 of the global connection ceiling (which scales with RAM) — on by default |
| `0` | explicitly disabled |
| `N` | explicit per-IP cap |

Rejected connections are counted in `zion_connections_rejected_per_ip`. Background: [hardening docs](https://fabriziosalmi.github.io/zion/security/hardening).

## ACME auto-HTTPS (Let's Encrypt)

The release binary and official container include ACME; a local `cargo build` needs `--features acme` (or `--features dist`) — see [[Feature-Flags]]. Zion answers the HTTP-01 challenge in-memory on the `:80` listener (no route needed), so port 80 must be reachable from the internet. `cert_path`/`key_path` still hold the certificate: on a fresh host they need a short-lived bootstrap cert so `:443` binds (`zion init --hostname app.example.com --email ops@example.com` generates one), and ACME replaces it on first boot, then renews and hot-reloads with no connection drop.

```toml
[tls]
cert_path = "/etc/ssl/zion/tls.crt"   # bootstrap cert; ACME writes the real one here
key_path = "/etc/ssl/zion/tls.key"

[tls.acme]
email = "ops@example.com"
domains = ["example.com", "www.example.com"]
renew_before_days = 30                # default
state_dir = "/var/lib/zion/acme"      # default; runtime-written, must be writable
# Test against staging first, then remove for production:
# directory_url = "https://acme-staging-v02.api.letsencrypt.org/directory"
```

Watch `zion_acme_renewals_total` / `zion_acme_renewal_failures_total`. Full lifecycle and troubleshooting: [ACME docs](https://fabriziosalmi.github.io/zion/config/acme).

## mTLS with X-Client-Cert-Fingerprint

Downstream client-certificate verification: set a CA bundle and an auth mode in `[tls]`. On a verified handshake Zion forwards the leaf certificate's identity to the upstream as `X-Client-Cert-Fingerprint: sha256:<64 hex chars>` (SHA-256 of the leaf DER — the same convention as nginx's `$ssl_client_fingerprint`). The inbound header is always stripped before forwarding, so upstreams can trust it as Zion's attestation.

```toml
[tls]
cert_path = "/etc/ssl/zion/tls.crt"
key_path = "/etc/ssl/zion/tls.key"
client_ca_path = "/etc/ssl/zion/client-ca.crt"
client_auth = "required"    # "none" (default) | "optional" | "required"
```

Rotating a client cert produces a new fingerprint — pin the roster upstream accordingly. Details: [hardening docs](https://fabriziosalmi.github.io/zion/security/hardening); threat-model context in [[Security]].

## Access log tuning

By default the structured access log (one `tracing` event per request under the `access` target) carries no request headers. Opt in per header with `[access_log]`, and redact sensitive values through the same `[redact]` policy that protects the audit log — a redacted header is replaced by `<redacted:N>` (N = original byte length). The mTLS fingerprint is surfaced as a dedicated `mtls_fp` field when present (`mtls_fingerprint = true` is the default; it is never redacted — the value is already a hash).

```toml
[access_log]
include_headers = ["user-agent", "authorization", "host", "x-forwarded-for"]
mtls_fingerprint = true    # default

[redact]
headers = ["authorization", "cookie", "x-api-key"]
query_params = ["token"]
```

Budget note: with 5 headers emitted expect roughly 500 B per request versus ~120 B with the default empty list — size your log shipper accordingly. Field-by-field schema and JSON output (`[server] log_format = "json"`): [observability guide](https://fabriziosalmi.github.io/zion/guide/observability) and [[Observability]].

## JA4 TLS fingerprinting

`[tls.fingerprint]` (build feature `tls-fingerprint`) adds JA4 ClientHello fingerprinting with `off` / `shadow` / `allowlist` modes, per-fingerprint connection rate limits, and pre-handshake drops. It is a page of its own: see [[JA4-Zero-Trust-Gate]] for the shadow-first rollout recipe.
