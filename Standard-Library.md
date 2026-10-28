# Standard Library

Most of what siox knows about values is written in siox, in `std/`: the
logic truth tables, the vector operators and the fixed and floating-point
formats. The compiler only checks and generates code. A small `core` (the
operator traits, `Bool`, the built-in macros) is compiled into `sioxc`.

The **prelude** is loaded automatically: `Bit`, `Logic`, `unsigned`,
`signed`, `sext`, `time` and `frequency`. Everything else is imported with
`use`:

```siox
use std::fixed::ufixed;
use std::math::{sqrt, PI};
```

| Module | VHDL counterpart | What's in it |
| --- | --- | --- |
| `std::logic` | `std_logic_1164` | `Bit`, `Logic` and their operators, resolution |
| `std::bits` | `numeric_std` | `unsigned[N]`, `signed[N]`, `resize`, `sext`, bit methods (`count_ones`, `leading_zeros`, …) |
| `std::numeric` | `natural`/`positive` subtypes | ranged integers `Byte`, `Short`, `Int`, `Long`, `Positive`; rounding and overflow styles |
| `std::fixed` | `fixed_pkg` | `ufixed<W, F>`, `sfixed<W, F>` |
| `std::float` | `float_pkg` | `float<W, M>` with IEEE rounding, infinities and NaN |
| `std::math` | `math_real`, `math_complex` | `sqrt`, `sin`, `exp`, `pow`, `abs`, `min`, `max`, …; `Complex` |
| `std::sim` | `time` | `time`, `frequency`, unit suffixes (`10ns`, `100MHz`) |
| `std::sync` | vendor CDC macros | `Sync2`, `PulseSync`, `ResetSync`, `EdgeDetect` |
| `std::text` | `'pos`/`'val` | encoding tables `Unicode` and `Ascii` for `Char` ↔ number |
| `std::fs` | `textio` | `read<T>(path)`, `exists(path)` |
| `std::rand` | — | deterministic `rand`, `uniform`, `randint`, `seed` (testbench) |
| `std::mem` | — | `swap`, `replace` |
| `std::ffi` | — | C types for `extern "C"`: `c_int`, `c_float`, `Handle`, … (see [[Calling C]]) |
| `std::attrs` | — | base metadata: `keep`, `top`, `clock`, `library`, `name` |

std is deliberately vendor-neutral. Memories, FIFOs and bus IP belong in
separate libraries, not in std.

**Reference:** [the standard library](https://github.com/Siox-lang/siox-paper/blob/main/docs/std.md).
