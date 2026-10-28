# Testbenches

A testbench is an entity marked `#[test]`. It instantiates the design under
test, drives its inputs over time and checks its outputs, the HDL counterpart
of a Rust `#[test]` function.

```siox
#[test]
entity CounterTest {}

impl CounterTest {
    let clk: Bit = '0';
    let rst: Logic = '1';
    let en: Bit = '1';
    let count: unsigned[8];
    let dut: Counter<W = 8> = { .clk = clk, .rst = rst, .en = en, .count = count };

    clock: process { clk = not clk after 5ns; }

    stimulus: process {
        await 10ns;
        rst = '0';
        for i in 0..9 { await clk.rising(); }
        assert!(count == 10, "ten rising edges, ten counts");
    }
}
```

A testbench's processes run concurrently, and each one moves through time with
`await` (see [[Processes and Time]]). A `let` inside a process is an ordinary
mutable local. A testbench can also call functions and methods,
`extern "C"` functions (see [[Calling C]]) and the testbench-only std
services below.

## Building and running

```console
$ sioxc --test counter.siox -o counter-tests
$ ./counter-tests                      # run every test
$ ./counter-tests CounterTest          # run the tests whose name matches
$ ./counter-tests -o trace.vcd         # also write a waveform (.vcd or .fst)
```

`sioxc` only compiles. The executable holds every `#[test]` entity in the
file, prints one line per test, and exits with status 0 when all pass. A file
with no tests reports zero tests.

Waveforms take the format from the extension: `.fst` is compressed, `.vcd`
is portable text, and passing `-o` twice writes both. Several tests share one
timeline in a single file.

## Checking and reporting

| Call | Effect |
| --- | --- |
| `assert!(cond, "message")` | fails the test when `cond` is false |
| `print!("x = {}\n", x)` | prints; enums and logic print symbolically (`Idle`, `'Z'`) |
| `warn!(…)`, `error!(…)` | report a warning or an error |
| `stop()` | ends the test, passed so far |
| `finish()` | ends the simulation |

A failure prints the message, then `--> file:line:col` with the source line
and a caret, so a CI log points at the statement without a debugger. A ranged
value leaving its range, a division by zero and a failed file read are
reported the same way.

`print!` takes Rust's format specs: `{:x}`, `{:08b}`, `{:>6}`, `{:.3}`,
and `{:?}` for the built-in form (`Pair { a: 1, b: 2 }`). A type can print
itself by implementing `Display`.

## Randomness

`rand()`, `uniform()`, `randint(low, high)` and `seed(value)` give a
deterministic random sequence in a testbench: the same seed, the same run.
Hardware has no random source, so calling them there is an error.

## Test data from files

```siox
let rom: unsigned[16][256] = read<unsigned[16]>("rom.bin");   // raw little-endian
let banner: string = read<string>("banner.txt");              // UTF-8
if exists("golden.bin") { … }
```

Paths resolve relative to the source file, so a test and its data travel
together. A missing file fails the test with its path. In a hardware signal's
initializer, the same `read` is a compile-time ROM image.

## A suite of tests

`scripts/test-corpus.sh` in the compiler repository compiles and runs every
`.siox` file in a directory. The [siox-tests](https://github.com/Siox-lang/siox-tests)
corpus is run that way in CI.

**Reference:** [testing](https://github.com/Siox-lang/siox-paper/blob/main/docs/testing.md), [simulation](https://github.com/Siox-lang/siox-paper/blob/main/docs/simulation.md).
