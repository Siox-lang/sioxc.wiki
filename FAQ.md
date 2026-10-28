# FAQ

**Is siox synthesizable?**
Not yet. Phase 1 is simulation. A vendor-neutral RTL output for synthesis
tools is planned for Phase 3.

**How does it compare to VHDL?**
The hardware model is VHDL's: nine-value logic, resolved nets, delta cycles,
processes, `'event` attributes, inclusive ranges, `integer`/`natural` that
error rather than wrap. The surface is Rust's: modules, `use`, traits,
generics, `match`, `impl` blocks and macros.

**Why does `let x = 5;` fail?**
Every `let` states its type, `let x: integer = 5;`, because in hardware the
type is the storage.

**Why does `0..3` give four iterations?**
Ranges are inclusive, as in VHDL's `0 to 3`, and directional: `3..0` counts
down.

**My `unsigned[8]` addition lost its carry.**
Vector arithmetic keeps the operand width and wraps. Widen first:
`resize(a, 9) + resize(b, 9)`.

**Where is the clock type?**
There isn't one. Any `Bit` or `Logic` signal is a clock when you ask
`clk.rising()`.

**Can I use a `Logic` in an `if`?**
No, compare it: `if l == '1'`. A metavalue then can't silently count as true.

**How do I call my C model from a testbench?**
Declare it in `extern "C"`, compile the C file with `clang -c` and pass the
object with `--link`. See [[Calling C]].

**Does `sioxc` run my tests?**
No. `sioxc --test` builds an executable, and you run that. The executable
owns test filtering and waveform output.

**Where's the full specification?**
In the [reference documentation](https://github.com/Siox-lang/siox-paper/blob/main/docs/README.md);
[language.md](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md) is
the authority on syntax and semantics.
