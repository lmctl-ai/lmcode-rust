# AGENTS.md

`lmcode-rust` is the experimental Rust runtime for lmscript/lmcode bytecode v6: the `dslvm` crate (loader, structural verifier, stack VM, typed host registry), a conformance runner and a router example host. The workspace has no external crate dependencies. See README.md.

Start with `durable-memory/index.md` for design notes, decisions, gotchas and open items.

## Relationships

```repo-map
repo: lmctl-ai/lmcode-rust
depends_on: lmctl-ai/lmcode, lmctl-ai/lmcode-cpp
dependents: lmctl-ai/lmclean, lmctl-ai/lmcode-rust-sample, lmctl-ai/lmprobe, lmctlhq/lmpdf
```

## Build and test

- `cargo test --workspace` for library and conformance checks.
- `cargo run --bin dsl-conformance -- conformance/vectors` for the core vectors.
- `bash examples/router/test.sh` for router end-to-end checks (needs `curl` and a v6-capable `lmscript`; set `LMSCRIPT_BIN`/`LMSCRIPT_SOURCE` as described in `durable-memory/03-build-run-test.md`).
- `lmscript test.lms` runs the full driver.

## Rules for agents

- Files under `std/`, `conformance/`, `fixtures/` and the `*.lock` files are pinned upstream copies; update them via `scripts/`, not by hand.
- Keep the workspace free of external crates.
- Do not edit `.github/workflows` unless the task is about CI. `target/` is build output; do not commit it.
- Never commit secrets.
