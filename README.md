# parsec.gsa (`v0.2.1`)

Zero-dependency, Geisha-native, compiler-grade parser combinators for `native`, `wasm32`, `js`, and `ios`.

## Highlights

- **Geisha-native direct-style `?` unified with combinators**:
  - `pub type Parser s a = s -> Result a ParseFail` — a transparent function alias over register-unboxed `Result a ParseFail` (`{ i32, a, i32 }`, zero heap allocations on both `Ok` and `Err`).
  - Write grammar rules as plain Geisha `def` functions using native `?` and ordinary mutual recursion — zero Haskell-style currying operators (`<$>`/`<*>`/`*>`/`<*`/`>>=`) or `MkParser` wrappers — while composing seamlessly with `<|>`, `sepByVec`, `sepEndByVec`, `between`, `delimited`, `opt`, `manyVec`, `pratt`, and `recover`.
- **Dual-cursor `Cursor s snap | s -> snap` (`ByteCursor` + `TokCursor t`)**:
  - One combinator set works identically over raw UTF-8/byte buffers (`ByteCursor`) and pre-lexed token arrays (`TokCursor t` via `tokenize` / `tokenizeWith`).
  - Built-in newline-sensitive disambiguation (`hadNewline` / `sameLine` for `f(x)\n(y)`) and snapshot-safe `pushToken` splitting (e.g. splitting `>>` / `>>>` into `>` when closing nested generic types `Map<String, Vec<Option<Int>>>`, including atomic rollback on `backtrack` / `<|>`).
- **Dynamic Pratt precedence engine**:
  - `pratt` / `prattInfix` / `prattPrec` handle prefix unary ops (`-x`, `!x`), newline-aware postfix chains (`f(args)`, `.field`, `?`), and runtime-queried `1..N` precedence + left/right associativity for custom symbolic operators in a single register tail loop.
- **Compiler-grade 1D Geisha diagnostics & multi-error `recover`**:
  - `formatParseError` / `formatParseErrors` emit Geisha's 1D diagnostic format (`file:line:col: error[parse]: ...` + `near:` + `line N:` + `hint:`).
  - `recover(p, syncUntil, fallback)` + `parseTokensRecovering` / `parseRecovering` synchronize to `;` or declaration boundaries to return both a partial AST and all syntax errors in one pass.
- **Hardware SIMD & Clinger IEEE-754 fast paths**:
  - `std.simd` 16B/32B `U8x16`/`U8x32` fast paths for `quotedString` / `quotedStringSpan`, `ident` / `identSpan`, `skipSpaces`, `skipTrivia` (whitespace + `//` comments), `takeUntilByte`, and 256-byte `SimdByteSet` LUT scanners (`takeWhileByteSet`, `takeWhileChars`, `takeUntilByteSet`).
  - Clinger IEEE-754 exact register fast path for `floatLit` (`mant <= 2^53 - 1`, `|exp10| <= 22`, zero substring allocation).

## Installation

Add `parsec` to your `geisha.toml`:

```toml
[deps]
parsec = { git = "github.com/geisha-lang/parsec.gsa", version = "0.2.1" }
```

## Quick Example (Direct-Style `?` + `pratt` + `recover`)

```geisha
use std.option.{Option, Some, None}
use std.result.{Result, Ok, Err}
use parsec.{
    ByteCursor, ParseFail, InfixInfo,
    parse, bytePeek, byteFail, eatSymbol, expectSymbol, lex, commit,
    sepEndByVec, prattInfix, ident, decInt
}

def parseAtom(s: ByteCursor): Result Int ParseFail =
    if (bytePeek(s) == 40) {
        eatSymbol(s, "(")?;
        let v = parseExpr(s)?;
        expectSymbol(s, ")", "close `(` with `)`")?;
        Ok(v)
    } else lex(s, decInt)

def parseOp(s: ByteCursor): Result (InfixInfo Int) ParseFail = {
    let b = bytePeek(s);
    if (b == 43) { eatSymbol(s, "+")?; Ok(InfixInfo { op: 43, prec: 1, rightAssoc: false }) }
    else if (b == 42) { eatSymbol(s, "*")?; Ok(InfixInfo { op: 42, prec: 2, rightAssoc: false }) }
    else byteFail(s, "operator")
}

def parseExpr(s: ByteCursor): Result Int ParseFail =
    prattInfix(parseAtom, parseOp, (a, op, b) -> if (op == 43) a + b else a * b)(s)

def parseLet(s: ByteCursor): Result (String, Int) ParseFail = {
    eatSymbol(s, "let")?;
    commit(s);
    let name = lex(s, ident)?;
    expectSymbol(s, "=", "write `let name = <expr>`")?;
    let val = parseExpr(s)?;
    Ok((name, val))
}
```

## Benchmarks (`geisha bench`, Apple Silicon)

| Benchmark | `std.json` (hand-written) | `parsec v0.2` |
| --- | ---: | ---: |
| 1,000-string JSON array (`sepByVec(quotedString, ...)`) | 126.4 µs | **21.7 µs (5.8× faster)** |
| 1,000-string JSON array (`sepByVec(quotedStringSpan, ...)`) | 126.4 µs | **13.2 µs (9.6× faster)** |
| 1,000-float JSON array (`sepByVec(floatLit, ...)`) | 63.0 µs | **12.8 µs (4.9× faster)** |
| 17.8 KB nested JSON (200 objects, full DOM) | 67.1 µs (~265 MB/s) | **57.7 µs (~309 MB/s, min 55.8 µs)** |
| 64 KB identifier stream (`takeWhileChars` SIMD LUT) | — | **5.13 µs (~12.8 GB/s)** |
| Arithmetic expression (`prattInfix` + direct `?`) | — | **445 ns (2.25M ops/s)** |

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc parsec
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
MACOSX_DEPLOYMENT_TARGET=14.0 geisha bench
```
