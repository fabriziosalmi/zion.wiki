# Zion Edge Gateway

_High-performance TLS reverse proxy with a built-in WAF, written in Rust._

**Latest release: [v0.7.5](https://github.com/fabriziosalmi/zion/releases/tag/v0.7.5)** — "the JA4 release": the zero-trust TLS fingerprint gate ships complete, end to end.

This wiki is the **operator's companion** to Zion: quick starts, configuration recipes, runbooks, and feature deep-dives. It complements — and links into — the canonical documentation at **[fabriziosalmi.github.io/zion](https://fabriziosalmi.github.io/zion/)**; where the two could ever disagree, the docs site and the repository are authoritative.

## Start here

| If you want to… | Read |
|---|---|
| Run Zion in five minutes | [[Quick-Start]] |
| Configure routes, TLS, WAF, rate limits | [[Configuration-Cookbook]] |
| Fingerprint and gate TLS clients (JA4) | [[JA4-Zero-Trust-Gate]] |
| Migrate from nginx / Caddy / Traefik | [[Migration-Guide]] |
| Operate it: reloads, health, troubleshooting | [[Operations-Runbook]] |
| Wire up metrics, logs, dashboards | [[Observability]] |
| Choose build features and understand MSRV | [[Feature-Flags]] |
| Review the security posture, report a vulnerability | [[Security]] |

## What Zion is

A single static binary (or container) that terminates TLS and fronts your services with:

- **Routing** — path patterns and host-based routing, per-route cache/WAF/auth profiles, static file serving with conditional GET, ranges, and precompressed assets.
- **Protection** — request WAF, per-IP rate and connection limits, L7 tarpit, sovereign IP classification, and the JA4 zero-trust client-fingerprint gate.
- **TLS done properly** — rustls, ACME auto-HTTPS, mTLS with verified fingerprint forwarding, optional kTLS and HTTP/3.
- **Operability** — atomic hot-reload that keeps the last good config, Prometheus metrics, structured access logs, OTLP tracing export.

Every release ships 7 platform tarballs, a Windows zip, a PGO-optimized Linux build, `SHA256SUMS`, a CycloneDX SBOM, and a cosign-signed multi-arch container — see [[Security]] for verification.

## Community

- **Questions and ideas** → [GitHub Discussions](https://github.com/fabriziosalmi/zion/discussions)
- **Bugs** → [Issues](https://github.com/fabriziosalmi/zion/issues)
- **Vulnerabilities** → privately, per [SECURITY.md](https://github.com/fabriziosalmi/zion/blob/master/SECURITY.md) — never in a public issue
- **Changes** → [CHANGELOG](https://github.com/fabriziosalmi/zion/blob/master/CHANGELOG.md)
