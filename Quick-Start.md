# Quick-Start

_As of v0.7.5._

Zion is a high-performance TLS reverse proxy with a built-in WAF, written in Rust. This page gets a single instance terminating TLS in front of one upstream in minutes. It summarizes the canonical [quickstart guide](https://fabriziosalmi.github.io/zion/guide/quickstart) — go there for the full walkthrough.

Three install paths, fastest first:

| Path | Best for | Prerequisites |
|------|----------|---------------|
| Prebuilt binary from GitHub Releases | Bare-metal / VM deployments | none (static musl builds available) |
| Container from `ghcr.io` | Docker / Kubernetes | Docker or an OCI runtime |
| Build from source | Custom feature flags | Rust 1.82+ (1.88+ for `acme`, `auth`, `init`, `http3`) |

## Option A: Prebuilt binary (GitHub Releases)

Every [v0.7.5 release](https://github.com/fabriziosalmi/zion/releases) ships binaries for 7 targets as `tar.gz` / `zip` archives, named `zion-v0.7.5-<target>`:

| Target | Notes |
|--------|-------|
| `x86_64-unknown-linux-gnu` | |
| `x86_64-unknown-linux-musl` | fully static |
| `aarch64-unknown-linux-gnu` | |
| `aarch64-unknown-linux-musl` | fully static |
| `x86_64-apple-darwin` | |
| `aarch64-apple-darwin` | |
| `x86_64-pc-windows-msvc` | |

The release also carries `SHA256SUMS` and a CycloneDX SBOM (`zion-sbom.cdx.json`). Download and verify (needs `gh >= 2.49`):

```bash
gh release download v0.7.5 -R fabriziosalmi/zion \
    -p 'zion-v0.7.5-x86_64-unknown-linux-musl.tar.gz' \
    -p 'SHA256SUMS'
sha256sum --check --ignore-missing SHA256SUMS
gh attestation verify zion-v0.7.5-x86_64-unknown-linux-musl.tar.gz \
    --owner fabriziosalmi
```

The `gh attestation` step checks SLSA v1.0 build provenance: it fails if the artifact was not built by the public `release.yml` workflow. Details in [Supply Chain Security](https://fabriziosalmi.github.io/zion/security/supply-chain) and on the [[Security]] page.

The release binary includes automatic HTTPS (ACME/Let's Encrypt) — no rebuild needed for it.

## Option B: Container (ghcr.io)

The official image is distroless, multi-arch (amd64, arm64), runs as UID 65532, and exposes ports 443 and 80. It ships a default config at `/etc/zion/zion.toml`; mount your own over it and point `ZION_CONFIG` at it:

```bash
docker run -d \
  -p 80:80 -p 443:443 \
  -v /etc/ssl/zion:/etc/ssl/zion:ro \
  -v /path/to/zion.toml:/etc/zion/zion.toml:ro \
  -e ZION_CONFIG=/etc/zion/zion.toml \
  --name zion ghcr.io/fabriziosalmi/zion:v0.7.5
```

Verify the image signature before running (cosign keyless, `cosign >= 2.2`):

```bash
cosign verify ghcr.io/fabriziosalmi/zion:v0.7.5 \
    --certificate-identity-regexp "^https://github.com/fabriziosalmi/zion/\\.github/workflows/release\\.yml@refs/tags/v" \
    --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

Note: the image sets `HEALTHCHECK NONE` (distroless has no probe binary). Probe `/healthz` externally — Kubernetes probes, a sidecar, or a compose service with a shell.

## Option C: Build from source

```bash
git clone https://github.com/fabriziosalmi/zion.git
cd zion
cargo build --release
```

The binary lands at `target/release/zion` (~5 MB). The default build is a lean daemon; opt-in features (`acme`, `init`, `tui`, `http3`, `otel`, ...) are covered on the [[Feature-Flags]] page. The `dist` flavor (`--features dist`) is what the container ships.

Shortcut for a dev machine — one command to TLS in front of a local backend:

```bash
cargo build --release --features init,tui
./target/release/zion auto --upstream :3000   # ephemeral cert + config, runs daemon
```

## Minimal zion.toml

Every key below is in [zion.example.toml](https://github.com/fabriziosalmi/zion/blob/master/zion.example.toml), the commented reference config:

```toml
[server]
listen_http = "0.0.0.0:80"
listen_https = "0.0.0.0:443"

[tls]
cert_path = "/etc/ssl/zion/tls.crt"
key_path = "/etc/ssl/zion/tls.key"

[upstream.backend]
url = "http://127.0.0.1:8000"

[[route]]
path = "/{*rest}"
upstream = "backend"
```

Notes:

- `[upstream.name]` sections are the current format; the legacy flat `[upstreams]` table is deprecated.
- To enable the WAF on a route, define a `[waf_profile.<name>]` block and reference it with `waf_profile = "<name>"` on the route — recipes on the [[Configuration-Cookbook]] page.
- Zion validates the entire config at startup and exits with code 2 on any error (unknown upstream references, missing cert files, no routes).

For local testing without real certificates, generate a self-signed pair (dev only):

```bash
mkdir -p /etc/ssl/zion
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout /etc/ssl/zion/tls.key \
  -out /etc/ssl/zion/tls.crt \
  -days 365 -subj "/CN=localhost"
```

Alternatively, `zion init` runs an interactive wizard that detects local ports and generates `zion.toml`; self-signed cert generation needs `--features init` (included in release artifacts — without the feature the wizard prints the equivalent `openssl` command instead).

## First run

```bash
# Default config path: ./zion.toml
./target/release/zion

# Custom config path
ZION_CONFIG=/etc/zion/zion.toml ./target/release/zion
```

On startup Zion prints a platform capability matrix, ending with a `▶ READY` banner. Run `zion doctor` first if anything looks off — it checks fd limits, kernel, AES support, and port-bind permissions.

## Verify: /healthz and /metrics

Built-in endpoints, served on the regular listeners:

| Endpoint | Response | Access |
|----------|----------|--------|
| `GET /healthz` | `200 ok` | public — liveness probe |
| `GET /readyz` | `200 ready` | public — readiness probe |
| `GET /metrics` | Prometheus text format | internal source IPs only (`403` otherwise) |

`/healthz` and `/readyz` are answered inline before routing, with no upstream involved — but they deliberately sit behind the per-IP rate limiter, so probes can't be used to bypass it.

```bash
curl -k https://localhost/healthz    # => ok
curl -k https://localhost/readyz    # => ready
curl -I http://localhost/            # => 301 redirect to https://
```

Full endpoint reference (including `/_zion/snapshot.json` and cache purge): [Metrics & health endpoints](https://fabriziosalmi.github.io/zion/deploy/observability), summarized on the [[Observability]] page.

## Next steps

- [[Configuration-Cookbook]] — WAF profiles, caching, rate limiting, ACME, real-world route recipes.
- [[Operations-Runbook]] — hot reload, graceful shutdown, config validation, day-2 procedures.
- Migrating an existing nginx config? `zion import` converts it — see the [[Migration-Guide]].
