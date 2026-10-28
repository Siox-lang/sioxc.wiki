# siox

**siox** ("silicon oxide") is a hardware description language for digital
logic, with a compiler, `sioxc`, written in Rust. A siox design compiles to
native code: `sioxc` builds a self-contained test executable that simulates
the design event by event (delta cycles, like VHDL), checks assertions and
writes VCD or FST waveforms.

```siox
entity Counter<W: integer> { clk: Bit in, rst: Logic in, count: unsigned[W] out, }

impl<W: integer> Counter<W> {
    let value: unsigned[W] = 0;
    update: process {
        if clk.rising() {
            if rst == '1' { value = 0; } else { value = value + 1; }
        }
    }
    count = value;
}
```

The language borrows its syntax and type discipline from Rust (traits,
generics, `match`, modules) and its hardware model from VHDL (nine-value
`Logic`, resolved nets, `'event` attributes, processes).

## Status

siox is in **Phase 1: simulation first**. Parsing, checking, elaboration,
lowering and native simulation all work, and a corpus of about 250 programs
runs in CI. Synthesis (Phase 3) and analogue modelling (Phase 2) are later
work; see the [roadmap](https://github.com/Siox-lang/siox-paper/blob/main/docs/roadmap.md).

## Start here

| If you want to… | Read |
| --- | --- |
| build `sioxc` and simulate a first design | [[Getting Started]] |
| learn the language | [[Entities and Hierarchy]], [[Types]], [[Processes and Time]], [[Expressions and Operators]], [[Functions and Traits]], [[Macros and Attributes]] |
| test a design | [[Testbenches]], [[Debugging]] |
| reach C code or embed the compiler | [[Calling C]], [[Embedding and Editors]] |
| know what std offers | [[Standard Library]] |
| work on the compiler | [[How the Compiler Works]], [[Contributing]] |
| a quick answer | [[FAQ]] |

## Elsewhere

- **Reference documentation** (the authority on syntax and semantics):
  [language](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md), [standard library](https://github.com/Siox-lang/siox-paper/blob/main/docs/std.md),
  [simulation](https://github.com/Siox-lang/siox-paper/blob/main/docs/simulation.md), [testing](https://github.com/Siox-lang/siox-paper/blob/main/docs/testing.md),
  [interoperability](https://github.com/Siox-lang/siox-paper/blob/main/docs/interoperability.md),
  [architecture](https://github.com/Siox-lang/siox-paper/blob/main/docs/architecture.md).
- **Outstanding work:** the [project board](https://github.com/orgs/Siox-lang/projects/1).
- **Code:** [sioxc](https://github.com/Siox-lang/sioxc) (compiler),
  [siox-tests](https://github.com/Siox-lang/siox-tests) (example corpus),
  [siox-paper](https://github.com/Siox-lang/siox-paper) (reference docs and paper).
