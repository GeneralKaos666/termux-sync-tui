# AGENTS.md

## Scope and source of truth

- This repo is a **TUI-only** frontend. The official Python `termux-sync` CLI
  (`djunekz/termux-sync`) owns backup/restore, archives, manifests, `config.json`,
  and `packages.txt`; do not add a Rust CLI, archive logic, or schema changes here.
- The only Cargo binary is `termux-sync-tui`. `src/core/` is a small text/fs/error
  helper module used by the TUI, not a backup engine.
- Pre-cutover docs are stale: `docs/DECISIONS.md`, `docs/plans/*`, `docs/specs/*`,
  `cutover.sh`, `smoke-github.sh`, and parts of `CONTRIBUTING.md` /
  `docs/tui/README.md` still describe a bundled Rust `termux-sync` CLI, `app-cases/`,
  `tests/cli_integration.rs`, or two-binary installs. Trust `Cargo.toml`, `src/`,
  and `.github/workflows/` when docs conflict.

## Verification

Run from the repo root; CI Check order is fmt -> test -> clippy:

```bash
cargo fmt --all --check
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
bash tests/pty.sh     # real PTY run with tests/pty_fake.sh; needs script + timeout
bash tests/deb.sh     # deb packaging check; needs jq + dpkg-deb
```

- Single test: `cargo test --locked <name>`.
- `clippy -D warnings` enforces `missing_docs`: document every public item.
- `tests/pty.sh` rebuilds the debug binary and drives the TUI in a real terminal with
  a temporary `HOME`; run it after key-handling, rendering, startup, or shutdown changes.
- CI also builds Android targets with
  `cargo ndk -t arm64-v8a -t armeabi-v7a build --locked --release --bins`.

## CLI and event boundary

- `src/tui/ops.rs` spawns `termux-sync ... --json-events` and parses JSON Lines from
  stdout; human output goes to stderr. The authoritative protocol spec is upstream at
  `djunekz/termux-sync/docs/json-events.md`.
- `parse_event` is deliberately tolerant: missing or wrongly typed fields become
  defaults (`flex`), unknown fields and event kinds are ignored. Preserve this for older
  and newer CLIs.
- Strip ANSI/OSC/control characters from every storage-, log-, or subprocess-sourced
  string before rendering (`strip_line_controls` / `flex_list`). Do not bypass restore
  confirmation gates or protected-restore cancellation rules.
- `TERMUX_SYNC_BIN` overrides the CLI path and disables the capability-probe cache.
  Tests must point it at fake scripts (for example `tests/pty_fake.sh`), never the real
  CLI. Tests that mutate process environment must hold `ENV_LOCK` / `ScopedEnv`.
- `src/tui/data.rs` reads `config.json`, `manifest.json`, and `sync.log` read-only and
  deliberately omits secrets (`github_token`, `encrypt_password`). Never load secrets
  into TUI state.

## Layout and behavior

- `src/tui/mod.rs`: terminal setup/teardown, event loop, `--help`/`--version`, TTY
  check (non-TTY exits 2). `app.rs`: state, key/mouse handling, worker and operation
  polling. `ops.rs`: child process, event parsing, cancellation. `data.rs`: local reads
  and status probes. `ui.rs`: ratatui rendering and hit boxes. `history.rs`: private
  0600 history file.
- Options/env: `TERMUX_SYNC_BIN`, `TERMUX_SYNC_TUI_REDUCED_MOTION`/`--no-anim`,
  `TERMUX_SYNC_TUI_ASCII`/`--ascii`, and `NO_COLOR=1`.
- Keep the UI usable at the minimum 48×12 layout. Render tests use ratatui
  `TestBackend` and check wide (100×30) plus minimum sizes.

## Release and packaging

- `publish = false`; version is `0.2.0`. Release tags (`v*`) must match the
  `Cargo.toml` version, which `release.yml` verifies.
- `scripts/build-deb.sh <arch> <version> <bin-dir> <out-dir>` currently accepts only
  `aarch64` and packages only `termux-sync-tui`.
- Third-party GitHub Actions are pinned to commit SHAs. `.github/workflows/`,
  `scripts/`, `install.sh`, and `cutover.sh` require CODEOWNERS review.
- Root `fixtures/app*` are leftovers from the removed Rust CLI; live test fixtures and
  fake CLIs are under `tests/fixtures/` and `tests/`.
