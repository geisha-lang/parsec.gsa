# parsec.gsa

Zero-dependency, high-performance, Geisha-idiomatic parser combinators for `native`, `wasm32`, `js`, and `ios`.

## Highlights

- **Geisha HKT flavor**: `Parser` implements `Functor`, `Applicative`, and `Monad` from `std.control` (`fmap`, `pure`, `ap`, `<$>`, `<*>`, `>>=`), alongside `<|>`, `<*`, `*>`, `<?>`, and `<$`.
- **Compact 1D diagnostics**: `ParseError` + `formatParseError` lazily compute line/column numbers only on top-level failure, emitting Geisha-style 1D diagnostics with `cut` commitment and furthest-error tracking:
  ```text
  test.dsl:1:9: error[parse]: expected integer, found 'o'
    line 1: let x = oops
  ```
- **Extreme performance**:
  - Compact 2-cell mutable `ParseState` cursor; zero heap allocations on failure paths and unboxed `Option` / `Span` register returns.
  - Hardware SIMD fast paths (`std.simd` 16B/32B `U8x16` / `U8x32` across ARM64 NEON, x86-64 SSE4.2+/AVX2, and Wasm SIMD128) for `quotedString` / `quotedStringSpan`, `ident` / `identSpan`, `skipSpaces` / `skipHorizontalSpaces`, `takeUntilByte` / `skipUntilByte`, and arbitrary 256-byte `SimdByteSet` LUT scanners (`takeWhileByteSet`, `takeWhileChars`, `takeUntilByteSet`).
  - Clinger IEEE-754 exact register fast path for `floatLit()` (`mant <= 2^53 - 1`, `|exp10| <= 22`, zero substring allocation) and self-TCO register loops for all repetition (`manyVec`, `sepByVec`, `skipMany`, `foldMany`, `chainl1`, `chainr1`) and integer scanners (`uint`, `decInt`, `decInt64`, `hexInt`).
  - O(1) `ptrSliceFromStr` slicing, zero-rebox forwarding in wrapper combinators (`lexeme`, `between`, `<*`, `<|>`, `label`, `cut`, `peek`), and O(1) 128-entry `byteTable` first-byte dispatch.
- **Escape hatch**: `mkParser` and `state*` cursor accessors let hand-tuned leaf scanners compose seamlessly with algebraic combinators.

## Installation

Add `parsec` to your `geisha.toml`:

```toml
[deps]
parsec = { git = "github.com/geisha-lang/parsec.gsa", version = "0.1.0" }
```

## Quick Example

```geisha
use std.result.{Ok, Err}
use std.control.{(<$>), (<*>), (>>=), pure}
use parsec.{
    Parser, parse, formatParseError,
    between, fix, chainl1, skipByte, skipSpaces, lexeme, decInt,
    (<|>), (*>), (<$)
}

def exprParser(): Parser Int = {
    let lp = lexeme(skipByte(40));
    let rp = lexeme(skipByte(41));
    let addOp = (((a: Int, b: Int) -> a + b) <$ lexeme(skipByte(43)))
        <|> (((a: Int, b: Int) -> a - b) <$ lexeme(skipByte(45)));
    let mulOp = (((a: Int, b: Int) -> a * b) <$ lexeme(skipByte(42)))
        <|> (((a: Int, b: Int) -> a / b) <$ lexeme(skipByte(47)));
    let expr = fix((selfExpr) -> {
        let atom = lexeme(decInt()) <|> between(lp, rp, selfExpr);
        let term = chainl1(atom, mulOp);
        chainl1(term, addOp)
    });
    skipSpaces() *> expr
}
```

## Benchmarks (`geisha bench`, Apple Silicon)

| Benchmark | `std.json` (hand-written) | `parsec` (combinators) |
| --- | ---: | ---: |
| 1,000-string JSON array (`sepBy` List) | 28.3 µs | **15.1 µs (1.9× faster)** |
| 1,000-string JSON array (`sepByVec` Vec) | 28.3 µs | **12.8 µs (2.2× faster)** |
| 1,000-string JSON array (`quotedStringSpan` Vec) | 28.3 µs | **9.8 µs (2.9× faster, >1.0 GB/s)** |
| 1,000-float JSON array (`sepByVec(floatLit)`) | 57.1 µs | **12.3 µs (4.6× faster)** |
| 17.8 KB nested JSON (200 objects) | 68.6 µs (~259 MB/s) | **58.6 µs (~304 MB/s)** |
| Arithmetic expression (`chainl1` + `fix`) | — | **423 ns (2.37M ops/s)** |

## Development

```sh
geisha check
geisha doc parsec
geisha test
geisha bench
```
