<p align="center">
  <a href="https://github.com/ewanc26/sigi/actions/workflows/ci.yml"><img src="https://github.com/ewanc26/sigi/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/ewanc26/sigi/releases/latest"><img src="https://img.shields.io/github/v/release/ewanc26/sigi?sort=semver" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ewanc26/sigi?label=licence" alt="Licence"></a>
  <a href="https://github.com/sponsors/ewanc26"><img src="https://img.shields.io/github/sponsors/ewanc26?logo=githubsponsors&logoColor=white&label=sponsors" alt="Sponsor"></a>
</p>

# Sigi

A pure symbolic stack language with a C++20 compiler frontend that emits C source. In `--run` mode, `sigic` invokes a host C compiler to build and run that generated source.

**Character set:** `!@#$%^&*()-+=[]{}|;:'",.<>/?\~` plus digits `0-9`

All syntax is symbolic. No alphanumeric keywords. User-defined names are prefixed with `.`.

> Also available on [Tangled](https://tangled.org/ewancroft.uk/sigi)

## Install

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

The binary is `build/sigic`.

## Usage

```sh
# Generate C source (the output path is required)
sigic hello.si -o hello.c

# Generate C and compile/run it (uses gcc by default)
sigic hello.si --run
sigic hello.si --run --cc clang
```

The current C++ compiler is an early implementation and does not yet cover the full symbol reference below. Its end-to-end path supports numeric, string and character literals, basic stack manipulation, arithmetic, comparisons, logical NOT (`~`), numeric/character I/O, and numbered variable access/storage. Basic `while` loops (`[...]`), if-else blocks (`{ then ; else }`), and loop `break` (`<>`) and `continue` (`w`) are implemented and smoke-tested. Function definitions/calls, named variables, math built-ins, and the advanced memory, FFI, and aggregate facilities remain unsupported end-to-end. Unsupported operations now report a compiler error instead of being silently omitted. See [the audited compiler status](docs/compiler-status.md) for the current boundary and architecture.

The current runtime validates numbered-variable store indices before casting and routes character output through a checked integer conversion helper.

The interactive REPL and `--interpret` mode are not implemented. `sigic` requires a source-file path and either `-o <file>` or `--run`.

## Symbol reference

The table below records the intended language surface, not a claim that every entry is available in the current C++ compiler. Consult [the compiler status](docs/compiler-status.md) before relying on a feature that is not covered by the current end-to-end tests.

| Symbol | Name | Effect |
|--------|------|--------|
| `!N` | PUSH | Push number N: decimal, `0x` hex, `0b` binary, leading-0 octal, fractions and decimal exponent notation (for example, `!1e100`); `u`/`l`/`ll`/`ul`/`ull` suffixes push a typed integer (untyped numbers are `f64`). Prefixes and suffixes are lowercase only, because uppercase letters are operators: `!2L` is push 2 then LOG. Write INTDIV as a spaced `l` after a literal, e.g. `!7 !2 l` |
| `@` | DUP | Duplicate top of stack |
| `#` | SWAP | Swap top two elements |
| `$` | DROP | Discard top of stack |
| `+` | ADD | Pop b, pop a → push a + b |
| `-` | SUB | Pop b, pop a → push a - b |
| `*` | MUL | Pop b, pop a → push a * b |
| `/` | DIV | Pop b, pop a → push a / b |
| `%` | MOD | Pop b, pop a → push fmod(a, b) |
| `=` | EQ | Pop b, pop a → push 1 if equal, else 0 |
| `<` | LT | Pop b, pop a → push 1 if a < b |
| `>` | GT | Pop b, pop a → push 1 if a > b |
| `~` | NOT | Pop a → push 1 if zero, else 0 |
| `\|` | PRINT | Pop and print as number |
| `^` | PRINTC | Pop and print as character |
| `?` | INPUT | Read number from stdin |
| `:` | STORE | Pop address, pop value. A pointer stores the value through it; a number names a variable slot |
| `:.name` | STOREN | Pop value → store to named variable |
| `.name` | LOADN | Push value of named variable or call function |
| `<n>` | LOAD | Push value of variable n (digits 0-99) |
| `[ body ]` | WHILE | Loop while stack top nonzero |
| `{ then ; else }` | IF-ELSE | Pop condition, execute then or else |
| `{N body }` | FUNC | Define function N (0-99) |
| `{.name body }` | FUNCN | Define named function |
| `(N)` | CALL | Call function N |
| `(.name)` | CALLN | Call named function |
| `"text"` | STRING | Print characters; C escapes (`\n`, `\t`, `\xHH`, `\ooo`, `\uXXXX`, `\UXXXXXXXX`) decode to bytes. Any other escape, such as `\e`, is an error |
| `'x` | CHAR | Push character code; accepts C escapes such as `'\n`, `'\x41`, `'\101` |
| `\\` | COMMENT | Line comment |
| `/* body */` | BLOCK COMMENT | Multi-line comment |
| `S` | SIN | Pop a → push sin(a) |
| `C` | COS | Pop a → push cos(a) |
| `T` | TAN | Pop a → push tan(a) |
| `R` | SQRT | Pop a → push sqrt(a) |
| `P` | POW | Pop exp, pop base → push pow(base, exp) |
| `F` | FLOOR | Pop a → push floor(a) |
| `L` | LOG | Pop a → push log(a) |
| `E` | EXP | Pop a → push exp(a) |
| `M` | ABS | Pop a → push fabs(a) |
| `N` | ATAN2 | Pop y, pop x → push atan2(y, x) |
| `W` | RAND | Push random 0.0-1.0 |
| `X` | EXIT | Pop code → exit program |
| `Z` | TIME | Push current time in seconds |
| `_` | AINIT | Pop id, pop size → initialize array |
| `K` | AFREE | Pop id → free array |
| `O` | FILE_OPEN | Pop mode, pop len, pop chars → fd |
| `G` | FILE_READ | Pop fd, pop size → push bytes, read_len |
| `H` | FILE_WRITE | Pop fd, pop size, pop data → bytes_written |
| `Y` | FILE_CLOSE | Pop fd → close |
| `A` | ALOAD | Pop idx, pop id → push array[idx] |
| `a` | ASTORE | Pop idx, pop id, pop val → array[idx] = val |
| `U` | USLEEP | Pop microseconds → sleep |
| `B` | BITAND | Pop b, pop a → push a & b (integers) |
| `V` | BITOR | Pop b, pop a → push a \| b (integers) |
| `Q` | BITXOR | Pop b, pop a → push a ^ b (integers) |
| `J` | BITNOT | Pop a → push ~a (integer) |
| `D` | SHL | Pop b, pop a → push a << b (b in 0-63) |
| `I` | SHR | Pop b, pop a → push a >> b (b in 0-63) |
| `b` | LOGAND | Pop b, pop a → push 1 if both nonzero, else 0 |
| `v` | LOGOR | Pop b, pop a → push 1 if either nonzero, else 0 |
| `l` | INTDIV | Pop b, pop a → push a / b with C integer division |
| `f{ body }` | FOR | Pop count, run body that many times |
| `x "header" .name !N` | FFI_DECL | Declare C function `name` with N double arguments from `<header>`; a `.c` path is compiled and linked from the source's directory |
| `c .name` | FFI_CALL | Pop N arguments, call declared C function, push result |
| `d[ body ]` | DO-WHILE | Run body, then repeat while stack top nonzero |
| `q` | BREAK | Leave the innermost loop or switch |
| `w` | CONTINUE | Continue the innermost loop |
| `e{ .A .B .C !5 .D }` | ENUM | Declare integer constants; each takes the previous value + 1 unless followed by `!N` |
| `h.name` | LABEL | Define a goto label in the current function |
| `g.name` | GOTO | Jump to a label in the same function |
| `s{ k!n body m body }` | SWITCH | Pop selector; `k!n` starts a case, `m` the default; arms fall through as in C |
| `o.name` / `o<n>` | FUNC_REF | Push the index of a function |
| `p` | CALL_PTR | Pop a function index and call that function |
| `i.T` | CAST | Pop a, push it converted to type T (`f32`, `f64`, `ld`, `i8`, `u8`, `i16`, `u16`, `i32`, `u32`, `i64`, `u64`); integer casts wrap, out-of-range float casts exit 1. `ld` is C `long double`, whose width is the target's |
| `j.name` / `j<n>` | ADDRESS | Push a pointer to a named or numbered variable cell |
| `y` | DEREF | Pop a pointer, push the value it points to |
| `z` | SIZEOF | Pop a, push its size in bytes (`u64`) |
| `z.T` | SIZEOF_TYPE | Push the size in bytes of type T |
| `z.Name` | SIZEOF_AGG | Push the size in bytes of struct Name |
| `r.Name{ .f .T ... }` | DECL | Define struct Name; each member is `.name` then a scalar type or an earlier struct |
| `r.Name .obj` | DECL | Declare a struct object named obj |
| `r.Name .obj = { ... }` | DECL | Declare a struct object, filling members in order from a brace list; nested braces fill struct members, and missing members are zeroed |
| `u.Name{ .f .T ... }` | UNION | Define union Name; members share storage, each starting at offset 0 |
| `n.f` | MEMBER | Pop a pointer to a struct, push a pointer to its member f |
| `r .T [ !N ... ] .name` | DECL | Declare an array of scalar or struct type T with the given extents (one or more, after the type). A multi-dimensional array decays to a pointer to its rows. `+`/`-` on a pointer step by the size of what it addresses, so for a row pointer one step is a whole row |
| `r .static .T .name` / `r .const .T .name` | DECL | `.static` is the file-scope default (accepted for explicitness); `.const` objects cannot be assigned with `:.name`, and a store through a pointer to one (`j.name` or a member pointer) exits 1 at run time. Qualifiers go before the type, and only on objects, not on struct definitions |
| `t.Name .T` | TYPEDEF | Declare `Name` as an alias for scalar type T (top level only) |

## Error handling

- Unknown source characters and unsupported parser tokens produce a diagnostic with line and column.
- The C code generator rejects operations it cannot lower rather than silently dropping them.
- Semantic analysis is not implemented yet; undefined names, invalid control flow, stack underflow/overflow and other semantic/runtime errors are not comprehensively checked.
- The full language design below is not equivalent to the currently implemented compiler surface. See [the compiler status](docs/compiler-status.md).


## Examples

### Named identifiers

```
{.greet "Hello!\n"}
(.greet)

!42 :.answer
.answer |  \\ prints 42
```

### File I/O

```
!116 !101 !115 !116 !46 !116 !120 !116 !8 !1 O :.my_fd
!116 !101 !115 !116 !4 .my_fd H $
.my_fd Y
```

## Design

Every operation is a single character. No reserved words — only punctuation. Stack-based with postfix notation, making parsing trivial.

Inspired by Forth, Joy, and other concatenative languages.

## Support

If you find this project useful, consider supporting its development:

[![Ko-fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/ewancroft)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub%20Sponsors-30363D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sponsors/ewanc26)
[![Liberapay](https://img.shields.io/badge/Liberapay-A60000?style=for-the-badge&logo=liberapay&logoColor=white)](https://liberapay.com/ewanc26/)

Interactive terminal runs show this link at most once every 180 days. Set `SIGI_NO_SUPPORT_NOTICE=1` to turn it off.
## Licence

See [LICENSE](LICENSE) for the licence terms.

Copyright (C) 2026 Ewan Croft (ewanc26).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow and the checks required before opening a pull request.
