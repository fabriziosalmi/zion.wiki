# Feature Flags

_As of v0.7.5._

Zion's default build (`cargo build --release`, or `cargo install zion`) is a lean daemon: TLS termination, routing, WAF, caching, rate limiting, metrics. Everything else is opt-in via Cargo features, and the [`[features]` section of Cargo.toml](https://github.com/fabriziosalmi/zion/blob/master/Cargo.toml) is the authoritative source — its comments explain each gate's rationale. This page summarizes that matrix and the reasoning behind the release bundle.

The README's build-flavor cheatsheet:

```bash
cargo build --release                            # bare daemon
cargo build --release --features init            # + zion init wizard / zion auto dev mode
cargo build --release --features tui             # + zion top live dashboard
cargo build --release --features dist            # release bundle: acme + init (what the container ships)
cargo build --release --features acme            # + automatic HTTPS via Let's Encrypt (HTTP-01)
cargo build --release --features auth            # + JWT/OIDC authentication gate
cargo build --release --features http3           # + HTTP/3 QUIC listener
cargo build --release --features otel            # + OpenTelemetry tracing + OTLP export
cargo build --release --features fips            # + FIPS 140-3 build (aws-lc-rs validated backend)
cargo build --release --features geo-ita         # + Italian / EU sovereign edge classification
cargo build --release --features io-uring-accept # Linux 5.19+: single-shot accept
cargo build --release --features numa-aware      # + per-NUMA-node DashMap sharding (Linux multi-socket)

# "max" build
cargo build --release --features init,tui,acme,auth,http3,otel
```

## Feature matrix

`default = []` — no feature is on by default.

| Feature | What it enables | Notable deps |
|---|---|---|
| `acme` | Automatic HTTPS via Let's Encrypt (HTTP-01). See [ACME docs](https://fabriziosalmi.github.io/zion/config/acme). | `instant-acme`, `rcgen`, `base64`, `time` |
| `init` | `zion init` wizard / `zion auto` dev mode (writes config + a short-lived bootstrap cert). | `rcgen`, `time` |
| `dist` | Redistributable bundle = `acme` + `init`. What the container and release binaries ship. See below. | (union of the two) |
| `auth` | JWT/OIDC authentication gate. See [auth docs](https://fabriziosalmi.github.io/zion/config/auth). | `jsonwebtoken`, `reqwest` |
| `http3` | HTTP/3 QUIC listener. See [HTTP/3 docs](https://fabriziosalmi.github.io/zion/config/http3). | `quinn`, `h3`, `h3-quinn` |
| `tui` | `zion top` live dashboard. | `ratatui`, `crossterm` |
| `otel` | OTLP export of the always-on `tracing` spans to a collector (Tempo, Jaeger, Honeycomb, Datadog Agent, etc). See [[Observability]]. | `opentelemetry*`, `tracing-opentelemetry` |
| `fips` | FIPS 140-3 mode: swaps aws-lc-rs to its FIPS-validated build. See below. | `aws-lc-rs/fips` (`aws-lc-fips-sys`) |
| `geo-ita` | Bakes Italian ASN/CIDR data (gov / residential ISP / datacenter classes) into the binary. | none — data is `const` in-tree |
| `geo-eu` | EU-27 superset; implies `geo-ita`. | none |
| `sovereign-signals` | Gossip mesh for signal sharing (Phase 3). | none |
| `io-uring-accept` | Linux 5.19+ single-shot accept via io_uring. | `io-uring` (Linux-only) |
| `reqwest` | Helper feature toggling the optional `reqwest` dependency; pulled in by `auth`. | `reqwest` |

### Experimental tracks

Cargo.toml separates these under an "Experimental tracks" divider — build- and lint-clean, but not all exercised end-to-end in CI:

| Feature | What it enables | Notable deps |
|---|---|---|
| `tls-fingerprint` | Track D — JA4 TLS client fingerprinting (FoxIO standard): hand-rolled ClientHello parser + hasher (`src/tls_fp.rs`, issue #27). See below. | `sha2` (already in the tree transitively — zero new audited crates) |
| `ktls` | Track A — kTLS post-handshake offload: established rustls server connections switch to in-kernel TLS_TX/RX. Linux >= 5.10 with `CONFIG_TLS`. Not yet exercised end-to-end over a socket in CI (issue #52). | `ktls` |
| `numa-aware` | NUMA-aware DashMap sharding of `rate_map` and `inflight`, routed by the calling thread's NUMA node (issue #50). Single-socket / non-Linux: transparent (1 shard). Reads `/sys/devices/system/node/` directly — no libnuma. | none |
| `ml-waf` | Track C — ML-augmented WAF scoring: quantized ONNX model scored on the hot path with a strict latency budget. | `tract-onnx` (pure-Rust inference) |
| `sovereign-aimp` | Track B — AIMP as control plane: gossip of WAF rules / IP reputation via Merkle-CRDT. Implies `sovereign-signals`. Upstream API not semver-stable; the dep is a git pin. | `aimp_node` (git-pinned), `rmp-serde` |

## The `dist` bundle and the MSRV split

The official artifacts — the container image and every release binary — are built with `cargo build --release --locked --features dist` (see the [Dockerfile](https://github.com/fabriziosalmi/zion/blob/master/Dockerfile) and [release.yml](https://github.com/fabriziosalmi/zion/blob/master/.github/workflows/release.yml)). `dist = ["acme", "init"]`, so a deployed Zion always carries auto-HTTPS and the init wizard even though neither is in `default`.

Why they are *not* in `default` is an MSRV decision, stated in the Cargo.toml comment:

> It is NOT in `default` on purpose — acme/init pull an edition-2024 closure (time, rcgen, deranged) that raises the real build MSRV to 1.88, and the MSRV-1.82 CI job (`--no-default-features`) wouldn't catch it. So the lean default build (and `cargo install zion`) stays 1.82-clean, while the artifacts an operator actually deploys carry auto-HTTPS + the init wizard. Supply-chain cost is zero: cargo-deny/vet already audit --all-features.

The resulting split (the README badge reads "MSRV 1.82 core / 1.88 full"):

| Floor | Applies to | Enforced by |
|---|---|---|
| Rust 1.82 | Core binary, default features (`rust-version = "1.82"` in Cargo.toml) | CI `msrv` job: `cargo check --locked --no-default-features` on 1.82.0 |
| Rust 1.88+ | Opt-in features — `acme`, `auth`, `init`, `http3` — via transitive deps (`time`, `darling`, `icu_*`) | Regular clippy/test matrix on stable |

[rust-toolchain.toml](https://github.com/fabriziosalmi/zion/blob/master/rust-toolchain.toml) pins the recommended dev/CI compiler to `1.88.0` (bumped deliberately, never floating); the two floors evolve independently. Practical consequence: `cargo install zion` works on 1.82, but building `--features dist` (or anything in the 1.88 row) needs the pinned toolchain.

## `fips` caveats

`fips = ["aws-lc-rs/fips"]` swaps the `aws-lc-sys` backend for `aws-lc-fips-sys`, which compiles the AWS-LC FIPS module from source and verifies its integrity hash. Before enabling it, know:

- **Build toolchain**: requires CMake + clang capable of building the FIPS module from source.
- **Algorithm restrictions**: the FIPS module removes ChaCha20-Poly1305 from TLS 1.2 ciphersuites; TLS 1.3 ciphers are unaffected (and Zion negotiates TLS 1.3 by default). X25519 is not FIPS-approved — the approved ECDHE curves are P-256, P-384, P-521.
- **A FIPS binary is not a FIPS deployment**: key storage, audit-log retention, and the rest of the operational posture remain the operator's responsibility.

Full conformance posture, build validation steps, and the self-test behavior: [docs/security/fips.md](https://fabriziosalmi.github.io/zion/security/fips). See also [[Security]].

## `geo-*` data baking

`geo-ita` / `geo-eu` compile regional ASN/CIDR data directly into the binary — no GeoIP database, no runtime download, no syscall on the lookup path:

- Data lives in-tree as `const`/`static` tables: [src/sovereign/data_ita.rs](https://github.com/fabriziosalmi/zion/blob/master/src/sovereign/data_ita.rs) and [src/sovereign/data_eu.rs](https://github.com/fabriziosalmi/zion/blob/master/src/sovereign/data_eu.rs). Lookup is O(log N) binary search over sorted CIDR ranges, zero allocation, IPv4 + IPv6.
- The tables are regenerated weekly (Mondays 06:00 UTC) by the [sovereign-data.yml](https://github.com/fabriziosalmi/zion/blob/master/.github/workflows/sovereign-data.yml) workflow, which opens a refresh PR per region — so "baked" data is only ever as stale as the last merged refresh.
- Compiling the feature costs nothing at runtime: classification activates only when a `[sovereign]` section is present in `zion.toml`; absent that, the gate is never called.
- `geo-eu` is a superset and implies `geo-ita`; the EU model layers a RIPE country-level baseline under curated per-ASN role classes.

## `tls-fingerprint`

Track D bakes a JA4 client-fingerprint engine into the TLS accept path: a hand-rolled, bounds-checked ClientHello parser plus the FoxIO JA4 hasher. Deliberate properties, straight from the Cargo.toml comment:

- The only dependency is `sha2`, already resolved transitively — no new audited crates.
- It is MSRV-1.82-clean (no edition-2024 pull) and therefore **intentionally not part of `dist`**; build it explicitly with `--features tls-fingerprint`.
- Runtime behavior is driven by `[tls.fingerprint]` in `zion.toml` (`mode` = `off` / `shadow` / `allowlist`); the config parses even in feature-off builds, which warn when `mode != off`. Matched connections can be attested upstream via the `X-Client-TLS-JA4` and `X-Client-TLS-Allowlisted` headers.

Operating the gate — shadow rollout, allowlist curation, per-fingerprint rate limits — is covered in [[JA4-Zero-Trust-Gate]].

## For contributors: the CI flavor matrix

Feature-gated code means feature-gated breakage, so [ci.yml](https://github.com/fabriziosalmi/zion/blob/master/.github/workflows/ci.yml) lints each combo on its own (fail-fast disabled — each flavor can fail independently):

| Job | Flavors | Command |
|---|---|---|
| `clippy` | `default`, `all-features`, `acme`, `auth`, `http3`, `tui`, `init`, `geo-eu`, `numa-aware`, `ktls` | `cargo clippy --locked --all-targets <features> -- -D warnings` |
| `test` | `default`, `all-features` | `cargo test --locked <features> --no-fail-fast` |
| `msrv` | `--no-default-features` on 1.82.0 | `cargo check --locked --no-default-features` |
| `doc` | all features | `cargo doc --locked --all-features --no-deps --document-private-items` |

Notes for a pre-push check:

- Features without a dedicated clippy flavor (`tls-fingerprint`, `otel`, `ml-waf`, `sovereign-*`, `io-uring-accept`, `fips`, `dist`) are still linted and tested through the `all-features` leg — but a warning that only fires in a *specific* combination is caught by the per-flavor legs, so run the flavors you touched locally with `--all-targets`.
- `ktls` and `numa-aware` are build + lint only in CI: the kTLS upgrade needs the kernel TLS module and the NUMA bench needs bare metal, so neither is functionally gated there.
- The `msrv` job deliberately runs `cargo check` only — clippy on a pinned old toolchain produces noise.

## See also

- [[Quick-Start]] — which artifact to grab (they all ship `dist`).
- [[Configuration-Cookbook]] — the `zion.toml` sections that features unlock (`[tls.acme]`, `[sovereign]`, `[tls.fingerprint]`).
- [[Observability]] — what `otel` adds on top of the always-on `tracing` integration.
- [[Security]] — FIPS, supply-chain audits (`cargo-deny`/`cargo vet` run `--all-features`).
