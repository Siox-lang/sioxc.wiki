# Debugging

## Read the failure first

A failing test already names its source. An assertion, a range violation or a
run-time arithmetic error prints the message and the location:

```text
test m::T ... FAILED
    division by zero
  --> design.siox:12:24
   |
12 |     let q: integer = total / count;
   |                        ^
```

## Waveforms

`./tests -o trace.fst` records every signal of the hierarchy (see
[[Testbenches]]). Signal paths follow the elaborated tree: instance names, and
labelled generate blocks with their indices (`stages[2].s.q`).
`sioxc --emit tree file.siox` prints that tree.

## GDB

`-g` (`--debug`) emits DWARF that maps back to siox source and turns
optimization off:

```console
$ sioxc --test --debug fifo_test.siox -o fifo-tests
$ gdb ./fifo-tests
(gdb) break fifo_test.siox:26
(gdb) run
(gdb) print FifoTest::d::count
(gdb) next
```

Breakpoints go on siox lines, `next` steps statements, and variables are
named after the hierarchy (`FifoTest::d::count`). Inlined function calls show
as frames, with their arguments and locals. A value may show as
`<optimized out>` when the compiler didn't keep it.

## Inspecting the compiler's view

| Flag | Shows |
| --- | --- |
| `--emit expanded` | the source after macro expansion |
| `--emit ast` | the parsed syntax tree |
| `--emit tree` | the elaborated instance hierarchy |
| `--emit ir` | the digital IR: signals, drivers and processes |
| `--emit llvm-ir` | the generated LLVM IR (designs without `--test`) |

**Reference:** [the debugger section of testing.md](https://github.com/Siox-lang/siox-paper/blob/main/docs/testing.md#native-debugger-smoke-test).
