# AGENTS.md — Maintenance & PR Rules (`parsec.gsa`)

Zero-dependency, high-performance parser combinator library for Geisha (`native`, `wasm32`, `js`, `ios`).

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)` and `Test (darwin-arm64)`.

1. **Never edit or commit directly on `main` in `~/code/parsec.gsa`**:
   - Keep `~/code/parsec.gsa` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/parsec.gsa worktree add -b <type>/<topic> <workspace>/parsec-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after CI passes.
   - Do not self-merge breaking public API changes without user review.

## Performance & Architecture Invariants

1. **Zero external dependencies**: keep `geisha.toml` free of `[deps]` so `parsec` stays 100% pure Geisha and builds cleanly across `native`, `wasm32`, `js`, and `ios`.
2. **O(1) slicing only**: always use `ptrSliceFromStr(src, start, len)` on hot paths — never `strSlice` (which rescans `strlen`).
3. **Self-TCO register loops**: keep hot repetition and byte-scanning loops tail-recursive rather than allocating `Cell`s inside per-token loops.
4. **Zero-rebox forwarding & zero-alloc failure**: wrapper combinators (`lexeme`, `between`, `<*`, `<|>`, `label`, `cut`, `peek`) should return the inner `Option` directly; failure paths must only update `ParseState` in place and return `None`.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc parsec
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
MACOSX_DEPLOYMENT_TARGET=14.0 geisha bench
```
