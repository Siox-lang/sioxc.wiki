# How the Compiler Works

`sioxc` is one Rust crate, `siox`: a library and the `sioxc` binary. It's a
straight pipeline in which each stage uses only the stages before it:

```text
source → syntax → resolve → types → elab → ir → llvm → native executable
```

| Stage | Module | Does |
| --- | --- | --- |
| 1–2 | `syntax` | lexing, parsing, macro expansion, formatting |
| 3 | `resolve` | modules, `use`, visibility, names to definitions |
| 4 | `types` | type checking, traits, attributes, lints |
| 5 | `elab` | parameter values, the instance tree, port connections |
| 6 | `ir` | the digital IR: combinational drivers, event blocks and Process IR |
| 7 | `testbench` | finding `#[test]` entities |
| 8 | `llvm` | LLVM code for the design and its processes |
| 9 | `driver` | the command line; linking the object with the fixed runtime |

`compiler` holds the orchestration (`Compiler`, `CompileRequest`,
`Compilation`), so the command line and editor tools go through the same
path. `diag` (spans, diagnostics, error codes) is used everywhere.

## Ideas that shape it

- **Spans everywhere.** Every syntax node and most later data carry a source
  span, and every diagnostic has a stable code (`E-P003`, `W-P010`).
- **Best effort.** A stage returns a usable result on errors, so one run
  reports as many problems as it can.
- **Combinational vs. sequential.** The IR keeps continuous drivers apart from
  event-controlled updates. `clk.rising()` becomes `Event(clk) and
  Old(clk) == '0' and Current(clk) == '1'`.
- **One native path.** Hardware and testbench processes both lower to Process
  IR and then LLVM, and run on a fixed C runtime (`runtime/`) that does the
  scheduling and the VCD/FST output. Nothing is interpreted.
- **std over compiler.** Truth tables, value encodings and operator semantics
  are siox code in `std/`; the compiler holds only analysis and code
  generation.

## Simulation

The runtime is event-driven with delta cycles, like a VHDL simulator. A
vector of `Logic` carries a value plane (one bit per element) plus, only where
metavalues can occur, a discriminant plane, so `'X'` and `'Z'` survive
arithmetic and copies. [nvc](https://github.com/nickg/nvc) is the reference
simulator for logic behaviour.

**Reference:** [architecture](https://github.com/Siox-lang/siox-paper/blob/main/docs/architecture.md), [simulation](https://github.com/Siox-lang/siox-paper/blob/main/docs/simulation.md).
