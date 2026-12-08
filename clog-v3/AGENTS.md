# AGENTS.md

Centralized gRPC logging service (`clog`) built on `rmod` (Rust `1.100.0`, Edition 2024).

## Rust Toolchain (Global Devbox — Required)

Always use the global Devbox Rust environment configured at `~/.devbox/global/rust-1.100/devbox.json` (see `.taskfile`, `shell` function).

- **Never** install Rust globally, fall back to a system/Homebrew Rust installation, or create project-local `.rustup`/`.cargo` toolchains.
- Verify that `RUSTUP_HOME` and `CARGO_HOME` point to the global Devbox paths set by `~/.devbox/global/rust-1.100/set-env.sh`:
  - `RUSTUP_HOME="$HOME/.devbox/global/rust-1.100/.rustup"`
  - `CARGO_HOME="$HOME/.devbox/global/rust-1.100/.cargo"`
  - `LIBRARY_PATH` includes `"$HOME/.devbox/global/rust-1.100/.devbox/nix/profile/default/lib"`
- If not already inside the Devbox shell (`DEVBOX_SHELL_ENABLED=1`), execute Rust/Cargo commands through it:
  ```bash
  DEVBOX_PROJECT_CWD="$PWD" devbox run --config ~/.devbox/global/rust-1.100/devbox.json -- <command>
  ```
  (For interactive use, enter the shell via `./.taskfile shell`.)

## Architecture

The service runs in one of two modes selected by `SERVICE_MODE` (configured in `src/app/env.rs` and `src/app/setup.rs`):

- **Writer (`writer`, default):** Accepts gRPC `PushBatch` requests (`src/handler/grc/`), optionally writes to Postgres (`src/db.rs` when `DB_ENABLED=true`) and/or publishes to NATS JetStream (`src/nats.rs` when `NATS_ENABLED=true`).
- **Sync (`sync`):** Consumes batches from NATS JetStream (`src/nats_sync.rs`) and inserts them into ClickHouse (`src/ch.rs`).

## Dependencies & `rmod`

- `src/main.rs` aliases `rmod` as `chrono`, `prost`, `serde`, `sqlx`, `tokio`, and `tonic` (`extern crate rmod as ...`).
- Do **not** add those crates separately to `Cargo.toml`; use the re-exports from `rmod`.
- When updating the `rmod` git tag in `Cargo.toml`, run `cargo update` if `Cargo.lock` hits semver-compatible version conflicts on shared dependencies.

## Protobuf / gRPC Code Generation

- `src/grc/grc_clog.rs` is generated from `res/proto/grc-clog.proto` — **never edit `src/grc/grc_clog.rs` directly**.
- After modifying `res/proto/grc-clog.proto`, regenerate with `./.taskfile generate` (runs `res/proto-generator.sh` and formats `src/grc/*.rs` with `rustfmt --edition 2024`).
- Keep `tonic-build` in `res/proto-generator.sh` aligned with the `tonic` version re-exported by `rmod`.

## Commands & Verification

Use `.taskfile` commands (aliased as `task` inside the Devbox shell):

- `./.taskfile check` — runs `cargo check`, `cargo build`, `cargo clippy`, and `cargo fmt --check`. Run this after code changes.
- `./.taskfile test` — runs `cargo test -q -- --test-threads=1`.
- `./.taskfile generate` — regenerates `src/grc/*.rs` from `res/proto/grc-clog.proto`.
- `./.taskfile spell` — checks spelling via `spell-rs` (`cspell.json` / `cspell.txt`).

## Conventions

- Formatting follows `rustfmt.toml` (`max_width = 140`, `use_small_heuristics = "Max"`).
- Include the project copyright header on new Rust source files under `src/`.
- Add legitimate new domain terms/identifiers to `cspell.txt` if flagged by `./.taskfile spell`.
