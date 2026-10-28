# Types

siox keeps a small kernel of built-in types and builds the rest in the
standard library, as VHDL does with `std_logic_1164` and `numeric_std`.

## Numbers

| Type | What it is |
| --- | --- |
| `integer` | a signed 64-bit integer |
| `natural` | an unsigned 64-bit integer, 0 to 2^64 − 1 |
| `real` | an IEEE-754 double |
| `integer<lo..hi>` | a ranged integer, stored in the fewest bits that hold the range |

`integer` and `natural` are *mathematical* numbers, as in VHDL: dividing by
zero, or converting a value that doesn't fit, is a run-time error rather than
a wrap. `natural` arithmetic that leaves 0..2^64 − 1 is an error too. `real`
follows IEEE-754 like VHDL's `real`: `1.0 / 0.0` is infinity.

`integer` and `natural` don't mix implicitly; convert with `natural(i)` or
`integer(n)`, which check the range. A literal takes its type from context
(`let n: natural = 18446744073709551615;`). A ranged integer reports at run
time, with the signal's name, if a value leaves its range.

## Logic

| Type | Values |
| --- | --- |
| `Bit` | `'0'`, `'1'` |
| `Logic` | the nine IEEE 1164 values `'U' 'X' '0' '1' 'Z' 'W' 'L' 'H' '-'` |
| `Bool` | `true`, `false` |

`Logic` follows the `std_logic_1164` truth tables and resolves parallel
drivers. There is no clock type: any `Bit` or `Logic` signal is a clock when
you call `clk.rising()` or `clk.falling()` on it.

## Vectors

`unsigned[N]` and `signed[N]` are numeric vectors, like `numeric_std`'s
`unsigned` and `signed`. Their arithmetic is modular: it wraps.

```siox
let v: unsigned[8] = x"A5";             // 165; also o"…" and "1010…"
let s: signed[8] = -5;
let hi: unsigned[4] = v[7..4];          // a slice
let joined: unsigned[12] = { hi, v };   // concatenation, most significant first
let wider: unsigned[16] = resize(v, 16);
```

Assignment widths must match exactly, and arithmetic keeps the operand width.
`resize` changes it explicitly. `Logic[N]` is a vector of nine-value logic
that carries `'X'` and `'Z'` through operations.

## Structs, enums, tuples, arrays

```siox
enum State { Idle, Busy, Done }

struct Packet { pub tag: unsigned[4], pub data: unsigned[8], }

let p: Packet = Packet { .tag = 1, .data = 42 };
let q: Packet = Packet { ..p, .data = 7 };         // spread: copy p, change data
let pair: (integer, real) = (1, 2.5);              // pair.0, pair.1
let table: integer[4] = [10, 20, 30, 40];          // table[2] is 30
let st: State = State::Busy;
```

- **Enums** are finite states; the first variant is the default, and the
  compiler warns about a `match` that misses a variant.
- **Newtypes** give a representation a new name: `struct Celsius(integer);`.
- **Arrays** index from 0 by default; a declared range sets other labels.

## Fixed and floating point

The formats are type parameters, and the code lives in std:

```siox
use std::fixed::ufixed;
use std::float::float;

let gain: ufixed<8, 4> = ufixed<8, 4>(2.5);   // 8 bits, 4 of them fraction
let f: float<32, 23> = float<32, 23>(1.5);     // IEEE binary32
let back: real = real(f);
```

`sfixed<W, F>` is the signed fixed format. `float<W, M>` implements IEEE
rounding, infinities and NaN.

## Characters and strings

`Char` is a character, deliberately *not* a number: `'a' + 1` is an error.
Converting to a code goes through an encoding table (`std::text`).
`string` is an array of `Char`: `let s: string = "hello";`.

## Conversions

Conversions are constructors: `real(x)`, `unsigned[8](n)`,
`float<32, 23>(r)`, `integer(v)`. Mixed arithmetic promotes up a ladder,
`integer` → `unsigned`/`signed` → fixed → float → `real`: the higher
type wins. Storing a value still needs the exact type.

## Uninitialized values

A signal without an initializer starts at its type's default: the first enum
variant, or zero for numbers. `T::new()` names that value explicitly.

**Reference:** [language spec](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md) sections 3.7 to 3.9, 3.17,
3.23 to 3.26 and 3.28 to 3.29; [standard library](https://github.com/Siox-lang/siox-paper/blob/main/docs/std.md).
