# AGENTS.md — Maintenance & PR Rules (`parsec.gsa`)

Zero-dependency, Geisha-native, compiler-grade parser combinator library for Geisha (`native`, `wasm32`, `js`, `ios`).

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)` and `Test (darwin-arm64)`.

1. **Never edit or commit directly on `main` in `~/code/parsec.gsa`**:
   - Keep `~/code/parsec.gsa` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/parsec.gsa worktree add -b <type>/<topic> <workspace>/parsec-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after CI passes.
   - Do not self-merge breaking public API changes without user review.

## Performance & Architecture Invariants (`v0.3+`)

1. **Zero external dependencies**: keep `geisha.toml` free of `[deps]` so `parsec` stays 100% pure Geisha and builds cleanly across `native`, `wasm32`, `js`, and `ios`.
2. **Geisha-native direct-style `?` + combinators**:
   - `pub type Parser s a = s -> Result a ParseFail` must remain a transparent function alias over register-unboxed `Result a ParseFail` (no `Mk*` wrappers, no Haskell currying operators `<$>`/`<*>`/`*>`/`<*`/`>>=`; only `<|>` as symbolic choice operator).
   - Keep per-step value & state structs (`Span`, `CursorCtx`, `ByteCursor`, `TokEntry`, `TokSnap`, `InfixInfo`) within Geisha's `<= 64B` single-constructor unboxing limit.
3. **O(1) slicing only**: always use `ptrSliceFromStr(src, start, len)` on hot paths — never `strSlice` (which rescans `strlen`).
4. **Self-TCO register loops**: keep hot repetition (`manyVec`, `sepByVec`, `foldMany`, `pratt*`, `recover`) and scanner loops tail-recursive rather than allocating `Cell`s inside per-token loops.
5. **Zero global mutable state**: cursor, context, and snapshot metadata (`CursorAux`, `eofOff`, `fetchTok`, `pushStamps`, `nextStamp`) must live directly on its owner (`CursorCtx`, `TokCursor`, `TokSnap`) with zero module-level `Cell`s or global tables, so dropped cursors/closures are immediately reclaimed by GC and parse cost never grows with history.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc parsec
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
MACOSX_DEPLOYMENT_TARGET=14.0 geisha bench
```
