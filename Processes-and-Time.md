# Processes and Time

## Concurrent and sequential

Everything at the top level of an `impl` runs **concurrently**: each
continuous assignment and each process is its own driver, re-evaluated when
what it reads changes. Inside a `process`, statements run **in order**:

```siox
update: process {
    if clk.rising() {
        if rst == '1' { value = 0; } else { value = value + 1; }
    }
}
```

A process needs no sensitivity list; it reacts to every signal it reads.
Labels (`update:`) are optional and name the process in waveforms and the
debugger.

## Clocked logic

`clk.rising()` and `clk.falling()` are ordinary methods on any `Bit` or
`Logic` signal. They're built on two system attributes, which you can use
directly:

| Attribute | Meaning |
| --- | --- |
| `x'event` | `x` changed in this delta cycle |
| `x'old` | `x`'s value before that change |

So `clk.rising()` is `clk'event and clk'old == '0' and clk == '1'`.

Inside a clocked process, an assignment takes effect at the **next** state, as
a VHDL signal assignment does: every register reads the values from before
the edge. The last assignment in source order wins. Reset is ordinary logic:
an `if` on a reset signal.

## Delta cycles

Simulation is event-driven. When signals change, every driver that reads them
runs again in the next **delta cycle**, until nothing changes. Only then does
simulated time move on. Combinational logic therefore settles within one time
step, and a loop with no register in it is reported as a combinational loop.

## Time in testbenches

A testbench process moves through time with `await`:

```siox
await 10ns;              // wait a duration (fs, ps, ns, us, ms)
await clk.rising();      // wait for an edge
await count == 10;       // wait until a condition holds
```

`x = v after 5ns;` schedules a write for later without blocking, so a
free-running clock is a one-line process:

```siox
clock: process { clk = not clk after 5ns; }
```

`stop()` ends the test (passed so far) and `finish()` ends the simulation.
`await` belongs to testbenches; hardware processes react to events instead.

## Processes and functions

A process may call functions and methods. Their bodies inline, so a function
call in hardware is combinational logic. A function can't instantiate
hardware, and a testbench-only operation such as `rand()` or a C `void`
function can't be reached from hardware.

**Reference:** [simulation model](https://github.com/Siox-lang/siox-paper/blob/main/docs/simulation.md), and language spec
sections 3.10 to 3.16.
