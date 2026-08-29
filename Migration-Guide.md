# Migration Guide

_As of v0.7.5._

`zion import` converts an existing reverse-proxy config — **nginx**, **Traefik** (Docker-Compose labels), or **Caddy** — into a validated `zion.toml`. It turns "rewrite everything" into "review a diff". This page summarizes the workflow; the canonical reference is [guide/migrate](https://fabriziosalmi.github.io/zion/guide/migrate).

```bash
zion import nginx   /etc/nginx/sites-enabled/app.conf -o zion.toml
zion import traefik docker-compose.yml                -o zion.toml
zion import caddy   Caddyfile                         -o zion.toml
```

Full form:

```text
zion import <nginx|traefik|caddy> <path|-> [-o zion.toml] [--report file] [--strict] [--var KEY=VALUE]... [--acme-email EMAIL]
```

| Flag | Effect |
|---|---|
| `-o, --output <PATH>` | Write the converted config (default: stdout). Input `-` reads stdin; nginx `include` resolves relative to the input file. |
| `--report <PATH>` | Write the full findings report to a file (stderr always shows the partial/unsupported subset plus counts). |
| `--strict` | Exit 2 if any partial/unsupported finding exists — the CI-friendly "no un-reviewed semantics" gate. |
| `--var KEY=VALUE` | Supply a value for an environment placeholder (repeatable). Traefik imports also read the `.env` next to the Compose file. |
| `--acme-email <EMAIL>` | Contact address for the emitted `[tls.acme]` block when the source config doesn't carry one. |

Exit codes: `0` converted, `1` fatal (bad usage, unparseable input, or internal self-validation failure — nothing emitted), `2` `--strict` with partial/unsupported findings present.

## The honesty contract

The importer's governing rule is honesty over completeness. Every input directive lands in exactly one bucket, printed as a findings report:

| Bucket | Meaning |
|---|---|
| `convert` | Faithfully translated to a Zion equivalent. |
| `partial` | Translated with a stated semantic delta — read these. |
| `auto` | Zion does it built-in; the directive was dropped (e.g. security headers, http→https redirect). |
| `unsupported` | No faithful equivalent — needs a human decision, never silently mistranslated. |

Two guarantees hold for every source:

1. **Self-validation.** The emitted `zion.toml` is parsed, semantically checked, and its router built *before* it is written. The importer never emits a config the daemon would reject.
2. **No approximate translation.** A directive that cannot map cleanly becomes a loud `unsupported`/`partial` finding, not a plausible-but-wrong guess.

Attach the findings report (`--report`) to your migration PR — it is the record of what changed semantically.

## What converts, per source

### nginx

Reads `server` / `location` / `upstream` blocks, including `include` files.

- `server_name` → route `hosts` (exact, `*.domain`, and `.domain` apex+wildcard).
- `location` prefixes → path routes; `proxy_pass` → upstreams (deduplicated).
- The websocket `Upgrade` idiom → `mode = "websocket"`.
- `ssl_certificate`/`ssl_certificate_key` → `[tls]`; the `listen 80 … return 301` redirect server is dropped (`auto` — Zion's `:80` handler does this built-in).
- `client_max_body_size` → the imported WAF body cap, in shadow mode.
- `root` / `try_files` / `index` / `alias` → `mode = "static"` routes (SPA fallback included).

Not translated (each a finding): `rewrite`, `if`, `map`, per-route `deny`/`allow`, custom `error_page`, `auth_basic` (Zion auth is JWT/OIDC), regex `location` blocks.

### Traefik (Docker-Compose labels)

A declared-subset Compose reader extracts service names, labels (list and map form), and `command`/`entrypoint` — refusing anything it cannot parse, with a line number, rather than guessing.

- `traefik.enable=true` gates a service in.
- `routers.X.rule=Host(...) && PathPrefix(...)` → `hosts` + `path`.
- `services.X.loadbalancer.server.port` → an upstream at the Compose service name.
- `.tls.certresolver` plus the resolver's ACME email → native `[tls.acme]`.
- `${VAR}` placeholders resolve from the adjacent `.env` and `--var KEY=VALUE`; an unresolved variable is an explicit `unsupported` finding, never an invented value.

The headline finding: `--providers.docker=true` lands in `auto`, but it is the single biggest semantic delta of the migration. Zion has no service discovery — routes are frozen at import time, and a container added to the stack later is not exposed until you re-run the import.

### Caddy

Ships its own zero-dependency Caddyfile parser (no Caddy binary required).

- `handle` blocks → path routes + upstreams; `handle {}` → the catch-all.
- `{$DOMAIN}` site addresses → `hosts`; `:80` → a hostless route.
- `tls` + email → `[tls.acme]`; `auto_https` → an `auto` finding (TLS/HTTPS behavior is driven by Zion's `[tls]` block, not a global toggle).
- Most of a `header { … }` block evaporates into `auto` — Zion already injects the standard security headers and strips `Server`. A `Content-Security-Policy` becomes the route's `csp`.
- `root` + `file_server` → `mode = "static"`.

Not translated: `handle_path` (path rewriting), `respond` static responses, `encode` (Zion does not compress), named `@matcher`s.

## Deliberately not converted

These are `unsupported` on purpose; ADRs [0011](https://github.com/fabriziosalmi/zion/blob/master/docs/adr/0011-zion-import-nginx.md), [0012](https://github.com/fabriziosalmi/zion/blob/master/docs/adr/0012-zion-import-traefik.md), and [0013](https://github.com/fabriziosalmi/zion/blob/master/docs/adr/0013-zion-import-caddy.md) record why:

- **Path rewriting** (`strip_prefix` / `handle_path` / nginx `rewrite`) — Zion forwards the original path unchanged.
- **Arbitrary static responses** and **custom error pages**.
- **Response compression** — a deliberate product choice.
- **Regex / conditional routing** — Zion routes on literal path segments.

## Static sites and SPAs

An SPA build dir served next to a proxied API converts in one pass to Zion's `mode = "static"` (see [config/routing](https://fabriziosalmi.github.io/zion/config/routing)):

```toml
[[route]]
path = "/{*rest}"
hosts = ["app.example.com"]
mode = "static"
serve_dir = "/var/www/app/dist"
spa_fallback = true          # unmatched path -> index.html
```

`serve_dir` is derived exactly, not approximated. Static routes carry `ETag`/`Last-Modified` revalidation (304s), byte-range support, and optional `precompressed = true` for `.br`/`.gz` sidecars — so a cut-over doesn't regress browser caching. Recipes live in the [[Configuration-Cookbook]].

## The proof: the equivalence harness

The [equivalence harness](https://github.com/fabriziosalmi/zion/tree/master/tests/equivalence) is the mechanism that makes the import trustworthy — real instances, no mocks. For a scenario, `run.sh`:

1. starts the real original proxy on the scenario's config,
2. runs `zion import` on that same config and prints the findings,
3. starts real Zion on the converted `zion.toml`,
4. replays every `(Host, path)` request in the corpus against both,
5. diffs the backend that answered — request by request.

The exit code is the verdict: `0` only when every request either matched identically or diverged **exactly** as the import report declared. Documented divergences are first-class: the corpus includes rows where nginx and Zion are expected to differ, asserted and cross-checked against the report's `partial` findings.

```bash
./tests/equivalence/run.sh                 # default scenario: multi-vhost
./tests/equivalence/run.sh caddy-basic     # or traefik-compose
```

Requirements: `docker`, `curl`, `openssl`, `bash` — no Rust toolchain (Zion runs from its published image; set `ZION_BIN` to test a locally built linux binary instead, which is also the CI path in `.github/workflows/equivalence.yml`). The source is auto-detected from the scenario directory (`nginx.conf`, `Caddyfile`, or `docker-compose.yml`), and adding a scenario is a config plus a `requests.txt` corpus — see the [harness README](https://github.com/fabriziosalmi/zion/blob/master/tests/equivalence/README.md).

## Validate before cutover

Treat the import as a proposal, not a fait accompli:

1. **Read every `partial` and `unsupported` finding.** They are the semantic diff between the old proxy and Zion.
2. **Fill in the placeholders.** Imported configs use placeholder cert paths (`/etc/ssl/zion/…`) unless ACME is emitted — point them at real files, or pass `--acme-email` to get a native `[tls.acme]` block and real auto-renewing certificates on first boot.
3. **Replay a request corpus** with the equivalence harness. Every difference must be one you declared, not one you discover in production.
4. **Run the WAF in shadow first.** Imported body caps land with `waf_shadow = true`: they log would-be blocks without enforcing until you have watched real traffic. See [[Security]] for the enforcement path.

For the operational side of the cutover itself — hot reload, rollback, health checks — see the [[Operations-Runbook]]; for a from-scratch config instead of an import, start at [[Quick-Start]].
