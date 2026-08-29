# Security

_As of v0.7.5._

This page is the hub for Zion's security posture: how to report vulnerabilities, what the binary hardens by default, what cryptographic evidence ships with every release, and where the canonical security documentation lives. The authoritative material is in [`docs/security/`](https://github.com/fabriziosalmi/zion/tree/master/docs/security) and [`SECURITY.md`](https://github.com/fabriziosalmi/zion/blob/master/SECURITY.md); this page summarizes and links.

## Reporting a vulnerability

Do **not** file public issues for security bugs. Use [GitHub Security Advisories](https://github.com/fabriziosalmi/zion/security/advisories/new) ("Report a vulnerability"). For supply-chain incidents — a published artifact that fails provenance verification — use the same channel and tag the report as `supply-chain`; a failed verification is treated as a P0 incident.

What to expect:

| Step | Commitment |
|---|---|
| Acknowledgement | Within 48 hours |
| Triage + reproduction | Within 5 business days, with a shared CVSS v3.1 severity assessment |
| Fix | Patch developed on a private branch; coordinated disclosure (GHSA, CVE when applicable), release cut from `master` |
| Postmortem | Published in `docs/security/` for any high/critical-severity issue |

Include the affected component (`src/<module>.rs`), reproduction steps with a minimal `zion.toml` if relevant, a proof-of-concept where possible, and an impact assessment. Security fixes ship in the **latest release only** — there is no LTS branch; versions below v0.7.5 receive nothing.

## Hardening posture

The canonical reference is [security/hardening](https://fabriziosalmi.github.io/zion/security/hardening). Verified highlights of what the binary does by default:

- **TLS 1.3 only**, with 0-RTT replay protection: non-idempotent methods (`POST`, `PUT`, `PATCH`, `DELETE`) on early data receive `425 Too Early` (RFC 8470); only `GET` and `HEAD` are allowed on 0-RTT data.
- **Security headers on every HTTPS response**: `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, a restrictive `Permissions-Policy` — and the `Server` header is removed.
- **Tight protocol limits**: method whitelist (`GET POST PUT PATCH DELETE HEAD OPTIONS`, everything else `405`), URI paths capped at 8,192 bytes (`414`), max 64 headers in a 16 KB buffer (vs hyper's 100 / 400 KB defaults), 10-second TLS handshake timeout, RAM-sized connection semaphore.
- **Spoof-resistant client identity**: `[server] xff_mode = "append" | "rewrite" | "drop"` controls the outbound `X-Forwarded-For` chain (use `rewrite` when Zion is the front edge); `X-Real-IP` is always set from the resolved client IP and never trusted from inbound headers.
- **Internal-only routes**: routes marked `internal_only = true` are restricted to private IP ranges; external requests receive `403 Forbidden`. Per-IP rate limiting via `[server] rate_limit_rps` (default `0` = disabled) returns `429`.

Config changes and certificate rotation apply via hot-reload without a restart; an invalid config is rejected and the previous snapshot keeps serving. See [[Operations-Runbook]] and [deploy/hot-reload](https://fabriziosalmi.github.io/zion/deploy/hot-reload).

## Threat model coverage

[security/threat-model](https://fabriziosalmi.github.io/zion/security/threat-model) maps every external surface against all six STRIDE categories, and each entry follows the same template: concrete attack scenario, in-binary mitigation, and the residual risk with its rationale. It is updated whenever a change adds a new external surface. Surfaces covered:

1. TLS termination (rustls + aws-lc-rs)
2. WAF gates (URI / body / headers / entropy / structural validation)
3. Request dispatch (router, rate-limit, CORS, traceparent)
4. Hot-reload (file watcher → `ArcSwap`, listener rebind)
5. Audit log (HMAC chain on disk)
6. Panic hook (last-gasp file)
7. Internal endpoints (`/metrics`, `/_zion/snapshot.json`, ACME challenge)
8. ACME / auth (opt-in feature paths)
9. Container / Helm deployment
10. Mesh (AIMP integration) — `--features sovereign-aimp`

The residual-risk column is the part worth reading before deployment: it states explicitly what the binary does *not* cover (e.g. no CT/OCSP/CRL enforcement for client certs, no L4 SYN-flood protection — that belongs to the network layer) so the boundary between Zion's job and the operator's is unambiguous.

## Supply-chain guarantees

Every release is built by the public `release.yml` workflow on GitHub-hosted runners and carries cryptographic evidence anchored in the Sigstore Rekor transparency log — no long-lived signing keys exist:

| Guarantee | Detail |
|---|---|
| SLSA v1.0 build provenance | For every binary (7 targets), the `SHA256SUMS` file, and every container image |
| Cosign keyless signature | On the multi-arch (amd64, arm64) container image at `ghcr.io/fabriziosalmi/zion` |
| CycloneDX SBOM | `zion-sbom.cdx.json` (CycloneDX 1.5 JSON) attached to each release and attested to the image digest |
| Reproducible builds | `SOURCE_DATE_EPOCH` wired through, archives normalized, toolchain pinned via `rust-toolchain.toml` |

Verification (full recipes in [security/supply-chain](https://fabriziosalmi.github.io/zion/security/supply-chain)):

```bash
# Binary: checksum + provenance bound to the artifact hash
sha256sum --check --ignore-missing SHA256SUMS
gh attestation verify zion-v0.7.5-x86_64-unknown-linux-musl.tar.gz \
    --owner fabriziosalmi

# Container: pin the digest, then verify the keyless signature
IMAGE=ghcr.io/fabriziosalmi/zion:v0.7.5
DIGEST=$(crane digest "$IMAGE")
cosign verify "${IMAGE}@${DIGEST}" \
    --certificate-identity-regexp "^https://github.com/fabriziosalmi/zion/\\.github/workflows/release\\.yml@refs/tags/v" \
    --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

### CI policy gates

[`supply-chain.yml`](https://github.com/fabriziosalmi/zion/blob/master/.github/workflows/supply-chain.yml) runs on every PR, daily at 06:00 UTC, and on every release tag. Blocking gates:

| Gate | What it enforces |
|---|---|
| `cargo audit` | `--deny warnings --deny unmaintained --deny unsound --deny yanked` against the RustSec advisory DB |
| `cargo deny` | Four-way matrix (`advisories`, `bans`, `licenses`, `sources`) with `--all-features`; config in [`deny.toml`](https://github.com/fabriziosalmi/zion/blob/master/deny.toml) — crates resolve from `crates.io` only |
| `cargo vet --locked` | Every transitive crate needs an audit verdict (imported feeds: mozilla, google, embark, bytecode-alliance, isrg, zcash), a local audit in `supply-chain/audits.toml`, or an explicit exemption in `supply-chain/config.toml`; tool pinned at `cargo-vet@0.10.2` |
| CodeQL | Rust + Actions semantic SAST (separate `codeql.yml` workflow) |

Informational (non-blocking): `cargo geiger` unsafe-surface report and OSSF Scorecard.

## Security-relevant features

| Capability | Build | Summary |
|---|---|---|
| WAF | Built-in | 5-gate fail-fast body pipeline (size, content-type, Aho-Corasick injection scan, Shannon entropy, JSON structural validation). No regex anywhere — DFA matching, immune to ReDoS by construction. Per-route via `waf_profile`, with `mode = "balanced"` or `"aggressive"` pattern sets. Denials return `400` (`413` for size). |
| mTLS | Built-in | Client-certificate verification via `client_ca_path` with `client_auth = "required"` or `"optional"`. The leaf cert's SHA-256 is forwarded upstream as `X-Client-Cert-Fingerprint: sha256:<64 hex chars>` so upstreams can pin identity without trusting client claims. |
| JA4 fingerprinting | `--features tls-fingerprint` | Pre-handshake JA4 ClientHello fingerprinting under `[tls.fingerprint]`: `mode = "off" \| "shadow" \| "allowlist"`, `on_unknown = "log_only" \| "drop"`, `on_unfingerprintable = "allow" \| "drop"`, per-fingerprint `rate_limit_cps`, and a ban set (`ban_ttl_secs`, default 600). Forwards `X-Client-TLS-JA4` / `X-Client-TLS-Allowlisted` to upstreams (inbound copies are stripped). See [[JA4-Zero-Trust-Gate]]. |
| Sovereign edge | `--features geo-ita` / `geo-eu` / `sovereign-aimp` | IT/EU origin classification over CIDR data baked into the binary (no GeoIP DB, no syscall); `[sovereign.enforce]` optionally promotes the tag to a `403` deny with an L7 tarpit escalation — off by default. `sovereign-aimp` adds an Ed25519-signed UDP gossip mesh (`[sovereign_aimp]`) for sharing WAF deltas and IP reputation with no central control plane; see [mesh/integration](https://github.com/fabriziosalmi/zion/blob/master/docs/mesh/integration.md). |

Minimal starting point for the two identity gates (mTLS is enforced at the TLS layer; JA4 `shadow` mode observes fingerprints without blocking, so you can build an allowlist from real traffic first):

```toml
[tls]
client_ca_path = "/etc/ssl/zion/client-ca.crt"
client_auth = "required"   # "none" (default) | "optional" | "required"

[tls.fingerprint]          # requires --features tls-fingerprint
mode = "shadow"            # count known/unknown, log, never block
```

Feature-gate mechanics and the full flag list are on [[Feature-Flags]]; working config snippets are in the [[Configuration-Cookbook]]. WAF denial and rate-limit counters are covered on [[Observability]].

## FIPS 140-3 posture

`cargo build --release --locked --features fips` swaps the crypto backend to the AWS-LC FIPS module (`aws-lc-fips-sys`, FIPS 140-3 Cert. #4759, integrity-verified at link time). TLS 1.3 handshake and record cryptography, the audit-log HMAC-SHA-256, and the session ticketer then run on validated code paths, with curves restricted to P-256/P-384/P-521.

Honest posture, stated plainly in [security/fips](https://fabriziosalmi.github.io/zion/security/fips): the FIPS build is **not wired into CI or the release pipeline** — there is no `-fips` release artifact, so a FIPS binary today is a manual build that does **not** carry the SLSA provenance the default binaries do. The validated module is AWS-LC's; the chain of custody for a self-built binary is the operator's to establish. A FIPS binary is also not a FIPS deployment — key storage, log retention, and physical security remain operator-side.

## Security documentation map

| Document | One-liner |
|---|---|
| [security/](https://fabriziosalmi.github.io/zion/security/) | WAF pipeline: 5-gate architecture, pattern families, entropy analysis, JSON validation |
| [security/threat-model](https://fabriziosalmi.github.io/zion/security/threat-model) | STRIDE analysis per external surface, with mitigation and residual risk for each |
| [security/hardening](https://fabriziosalmi.github.io/zion/security/hardening) | Runtime hardening defaults: headers, limits, timeouts, `xff_mode`, mTLS forwarding |
| [security/supply-chain](https://fabriziosalmi.github.io/zion/security/supply-chain) | SLSA provenance, cosign, and SBOM verification recipes; cargo-vet baseline workflow |
| [security/asvs](https://fabriziosalmi.github.io/zion/security/asvs) | OWASP ASVS v4.0.3 Level 2 mapping: control → implementation file → test evidence |
| [security/compliance-mapping](https://fabriziosalmi.github.io/zion/security/compliance-mapping) | SOC 2 + FedRAMP Moderate control mapping — the input an operator brings to their auditor |
| [security/fips](https://fabriziosalmi.github.io/zion/security/fips) | FIPS 140-3 build (`--features fips`) and its conformance posture |
| [security/tls-conformance](https://fabriziosalmi.github.io/zion/security/tls-conformance) | BoGo / RFC 8446 verification recipes |
| [SECURITY.md](https://github.com/fabriziosalmi/zion/blob/master/SECURITY.md) | Reporting policy, supported versions, release integrity summary |
