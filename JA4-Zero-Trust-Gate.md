# JA4 Zero-Trust Gate

_As of v0.7.5._

The marquee feature of v0.7.5 (issue #27): Zion fingerprints every TLS client **before the handshake** and can enforce a zero-trust allowlist on that fingerprint — unknown clients are dropped before a single byte of TLS is negotiated. The whole subsystem is behind `--features tls-fingerprint` and costs **zero overhead when off**: no ClientHello peek, no syscall, no allocation. Feature availability per build flavor is covered in [[Feature-Flags]].

## What JA4 is

[JA4](https://github.com/FoxIO-LLC/ja4/blob/main/technical_details/JA4.md) is FoxIO's standard TLS client fingerprint, computed from the ClientHello alone: TLS version, cipher suites, extensions, ALPN, and signature algorithms are normalized (GREASE values stripped, lists sorted — only the signature-algorithms list keeps wire order) into a string like `t13d1516h2_8daaf6152771_e5627efa2ab1`. Because the input is the client's TLS stack, not anything the application layer controls, the same browser produces the same JA4 across sites — and a bot pretending to be Chrome via `User-Agent` still shows its real TLS stack. Zion's implementation is a hand-rolled, fully bounds-checked parser in [`src/tls_fp.rs`](https://github.com/fabriziosalmi/zion/blob/master/src/tls_fp.rs); adversarial input yields a typed error, never a panic.

## How the gate works

On the :443 accept path Zion `MSG_PEEK`s the ClientHello (up to 4096 bytes, 3 s budget, multi-segment post-quantum hellos handled), computes the JA4, and decides — all before the TLS handshake, so a rejected client never costs a handshake. The peeked bytes stay in the kernel buffer for rustls to re-read.

| `mode` | Behavior |
|---|---|
| `off` (default) | No fingerprinting, no peek, zero overhead. |
| `shadow` | Compute JA4, count known/unknown, log — **never blocks**, whatever the other knobs say. |
| `allowlist` | Enforce: unknown fingerprints handled per `on_unknown`, unfingerprintable ClientHellos per `on_unfingerprintable`, plus per-entry rate limits and route restrictions. |

## Recommended rollout: shadow first

**Step 1 — observe.** Turn on shadow with an empty allowlist. Every connection counts as unknown; each one logs its JA4 (`tls-fp: unknown ClientHello fingerprint`), and upstreams see it in `X-Client-TLS-JA4`.

```toml
[tls.fingerprint]
mode = "shadow"
```

**Step 2 — build the allowlist, still in shadow.** Add the fingerprints you saw; watch `zion_tls_fp_known` vs `zion_tls_fp_unknown` until the unknown rate is what you expect to reject.

```toml
[tls.fingerprint]
mode = "shadow"

[[tls.fingerprint.allowed]]
name = "chrome-131"
ja4  = "t13d1516h2_8daaf6152771_e5627efa2ab1"
```

**Step 3 — enforce.** Switch to `allowlist`. The default `on_unknown = "log_only"` is a dry run; `"drop"` is the real gate. Config hot-reloads announce every enforcement-posture change (mode, `on_unknown`, `on_unfingerprintable`) in the log, so the moment enforcement begins is a log line — see [hot reload](https://fabriziosalmi.github.io/zion/deploy/hot-reload).

```toml
[tls.fingerprint]
mode = "allowlist"
on_unknown = "drop"
on_unfingerprintable = "drop"

[[tls.fingerprint.allowed]]
name = "chrome-131"
ja4  = "t13d1516h2_8daaf6152771_e5627efa2ab1"
```

## Policy knobs

| Key | Values | Default | Meaning |
|---|---|---|---|
| `on_unknown` | `log_only` \| `drop` | `log_only` | Fingerprint not in `allowed` (allowlist mode): observe, or close the socket pre-handshake. |
| `on_unfingerprintable` | `allow` \| `drop` | `allow` | ClientHello that could not be fingerprinted (peek timed out, record larger than the buffer, not TLS): availability-first `allow`, or fail closed. |
| `ban_ttl_secs` | `0`–`31536000` | `600` | Ban window for rejected unknown fingerprints; `0` disables the ban set. |

Zion warns at boot when `on_unknown = "drop"` is combined with the default `on_unfingerprintable = "allow"`: a client that sends an un-fingerprintable ClientHello bypasses the allowlist. Set `on_unfingerprintable = "drop"` for the strict posture. Conversely, an `allowlist` + `on_unknown = "drop"` config with an **empty** `allowed` list would drop every connection — Zion refuses to boot rather than start into a total outage.

### Ban semantics

With `on_unknown = "drop"`, a rejected unknown JA4 goes on a process-local ban set for `ban_ttl_secs`. Repeat connections with the same fingerprint are rejected on a fast path — one map lookup, a debug-level log instead of a warn per connection — so a single-fingerprint flood cannot flood the log. The allowlist is consulted **before** the ban set: hot-reloading a fingerprint onto the allowlist wins over a stale ban immediately. Bans survive config reloads but never outlive the process; for a permanent block, keep the fingerprint off `allowed` with `on_unknown = "drop"`.

### Per-fingerprint connection rate limit

Each allowlist entry accepts `rate_limit_cps` — a cap on **new TLS connections per second** for that fingerprint (connections, not HTTP requests: the gate runs before requests exist). Over-cap connections are dropped pre-handshake in `allowlist` mode and only counted in `shadow`. `0` (default) means no limit. Only the first denial per second is logged; every denial counts in `zion_tls_fp_rate_limited`.

```toml
[[tls.fingerprint.allowed]]
name = "corp-agent"
ja4  = "t13d1516h2_8daaf6152771_e5627efa2ab1"
rate_limit_cps = 50
allowed_routes = ["/api/{*rest}"]
```

### Per-fingerprint route restriction

`allowed_routes` limits which paths an allowlisted fingerprint may request — same pattern syntax and matching semantics as `[[route]] path` (see [routing](https://fabriziosalmi.github.io/zion/config/routing)). Empty (default) means no restriction. A request outside the list gets **403** in `allowlist` mode and is only counted in `shadow`. The deny is HTTP-level by design: at request time the handshake already happened, and on HTTP/2 a connection drop would kill unrelated in-flight requests.

Scope rules:

- The list is a positive grant over the **whole** request surface, built-in endpoints included — a restricted scraper needs `/metrics` on its list (the endpoint's own internal-IP gate still applies).
- `/healthz` and `/readyz` are exempt **structurally**: the gate itself allows them, on every protocol. A restriction list must never be able to 403 the load balancer's health check.
- Patterns are validated at boot; an invalid one refuses the config.

## Upstream identity headers

The computed identity rides the connection and is forwarded to upstreams on every request:

| Header | Value |
|---|---|
| `X-Client-TLS-JA4` | The connection's computed JA4. |
| `X-Client-TLS-Allowlisted` | The matching allowlist entry's `name`, when the fingerprint is known. |

These are Zion's own attestation, with the same anti-forgery discipline as the mTLS `X-Client-Cert-Fingerprint`: any inbound copy is **stripped unconditionally** before the verified values are injected — on every path, including plaintext :80 and builds compiled without the feature. A client can never smuggle a fake fingerprint identity to your upstream.

## Metrics

All six counters appear on `/metrics`; see [[Observability]] for the scrape setup.

| Metric | Counts |
|---|---|
| `zion_tls_fp_known` | JA4 fingerprints matching an allowlist entry (shadow or allowlist mode). |
| `zion_tls_fp_unknown` | JA4 fingerprints not on the allowlist (shadow or allowlist mode). |
| `zion_tls_fp_rejected` | Connections closed before the handshake by the JA4 allowlist gate. |
| `zion_tls_fp_banned_hits` | Rejections served by the JA4 ban fast path (already-banned fingerprint). |
| `zion_tls_fp_rate_limited` | Connections over a per-fingerprint `rate_limit_cps` (dropped in allowlist mode, observed in shadow). |
| `zion_tls_fp_route_denied` | Requests outside an allowlisted fingerprint's `allowed_routes` (403 in allowlist mode, observed in shadow). |

Note that early-gate denials never reach the access log (a JA4 is replayable client-controlled input, so per-connection logging would be an amplification lever) — the metrics are the operator signal.

## HTTP/3 caveat

The gate peeks a **TCP** ClientHello, so it covers the :443 TCP listener (HTTP/1.1 and HTTP/2). QUIC is out of scope today: HTTP/3 connections are not fingerprinted, carry no `X-Client-TLS-JA4` attestation to upstreams, and are not subject to the allowlist or `allowed_routes` gates. If you enforce a strict allowlist, weigh whether to keep [HTTP/3](https://fabriziosalmi.github.io/zion/config/http3) enabled on that vhost.

## Build and boot-time checks

```bash
cargo build --release --features tls-fingerprint
```

The `[tls.fingerprint]` block is always parsed, so a typo is a clear error on any build; a feature-off binary with `mode != "off"` warns loudly at boot that fingerprints will not be computed. With the feature on, the validator refuses configs that would deny all traffic, malformed JA4 strings, duplicate JA4 entries, invalid `allowed_routes` patterns, entry names that cannot become header values, and `ban_ttl_secs` over one year.

## See also

- [[Configuration-Cookbook]] — full `[tls]` context around the fingerprint block; canonical reference: [TLS configuration](https://fabriziosalmi.github.io/zion/config/tls)
- [[Operations-Runbook]] — hot-reload procedure for flipping enforcement postures safely
- [[Security]] — where the JA4 gate sits among Zion's other gates
- [CHANGELOG 0.7.5](https://github.com/fabriziosalmi/zion/blob/master/CHANGELOG.md) — the full release notes, commit by commit (#388, #390, #391, #396, #397, #398)
