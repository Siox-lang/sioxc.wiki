# Getting Started

This page builds `sioxc`, writes a small design with a testbench, runs it and
looks at the waveform.

## Build the compiler

You need Rust 1.90 or newer, **LLVM 23** (the backend links it through
`inkwell`) and **clang**, which links the test executables.

```sh
git clone https://github.com/Siox-lang/sioxc
cd sioxc
cargo build --release
```

The compiler is `target/release/sioxc`. It reads the standard library from
`std/` next to where you run it; elsewhere, pass `--std path/to/sioxc/std`.

## A first design

Save this as `counter.siox`:

```siox
module counter;

// A W-bit up-counter with synchronous reset and an enable.
entity Counter<W: integer> {
    clk: Bit in,
    rst: Logic in,
    en: Bit in,
    count: unsigned[W] out,
}

impl<W: integer> Counter<W> {
    let value: unsigned[W] = 0;

    update: process {
        if clk.rising() {
            if rst == '1' {
                value = 0;
            } else if en {
                value = value + 1;
            }
        }
    }

    count = value;
}
```

An `entity` declares the ports; its `impl` gives the behaviour. `value` is a
signal inside the counter, `update` is a process that runs whenever something
it reads changes, and `count = value;` is a continuous assignment. `Bit`,
`Logic` and `unsigned` come from the standard library prelude.

## A testbench

Add a `#[test]` entity to the same file. It instantiates the counter, drives a
clock and checks the result:

```siox
#[test]
entity CounterTest {}

impl CounterTest {
    let clk: Bit = '0';
    let rst: Logic = '1';
    let en: Bit = '1';
    let count: unsigned[8];

    let dut: Counter<W = 8> = { .clk = clk, .rst = rst, .en = en, .count = count };

    clock: process {
        clk = not clk after 5ns;   // a free-running 10 ns clock
    }

    stimulus: process {
        await 10ns;
        rst = '0';
        for i in 0..9 {
            await clk.rising();
        }
        assert!(count == 10, "ten rising edges, ten counts");
        print!("count = {}\n", count);
    }
}
```

`await` advances simulation time; `0..9` is inclusive, so the loop waits for
ten edges.

## Run it

`sioxc` compiles; it never runs anything itself. `--test` builds a native
executable holding every `#[test]` entity in the file:

```console
$ sioxc --test counter.siox -o counter-tests
built test binary counter-tests (run it to execute the testbench)
$ ./counter-tests
running 1 test
count = 10

test counter::CounterTest ... ok

test result: ok. 1 passed; 0 failed; 0 filtered out
```

The executable exits with status 0 when every test passes. Pass a name to run
a subset: `./counter-tests CounterTest`.

## See the waveform

```console
$ ./counter-tests -o trace.vcd     # or trace.fst, the compressed format
```

Open the file in [GTKWave](https://gtkwave.sourceforge.net/) or
[Surfer](https://surfer-project.org/). Signals are grouped by instance:
`CounterTest.dut.count` is the counter's output.

## Where next

- The language, a topic at a time: [[Entities and Hierarchy]], [[Types]],
  [[Processes and Time]].
- More on testbenches: [[Testbenches]] and [[Debugging]].
- Other things `sioxc` can emit: `--emit ast`, `--emit tree` (the elaborated
  hierarchy), `--emit ir`, `--emit llvm-ir`. Without `--test`, `sioxc
  counter.siox` builds a native object of the design for embedding.
