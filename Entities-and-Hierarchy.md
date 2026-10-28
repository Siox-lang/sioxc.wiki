# Entities and Hierarchy

A siox design is a tree of **entity instances**. An `entity` declares an
interface; an `impl` gives it behaviour and structure.

## Entities and ports

```siox
entity Adder { a: unsigned[8] in, b: unsigned[8] in, sum: unsigned[8] out, }

impl Adder {
    sum = a + b;
}
```

Each port has a direction:

| Direction | Meaning |
| --- | --- |
| `in` | driven by whoever instantiates the entity; read-only inside |
| `out` | driven by the entity |
| `inout` | driven from both sides and **resolved** (a tristate net) |

The entity body lists ports only; signals, processes and instances go in the
`impl`.

## Inside an impl

```siox
impl Blinker {
    let counter: unsigned[24] = 0;     // a signal with an initial value
    led = counter[23];                 // a continuous assignment

    tick: process {                    // a labelled process
        if clk.rising() { counter = counter + 1; }
    }
}
```

- `let name: Type [= initial];` declares a signal. Every `let` states its
  type; `let x = e` is an error.
- An assignment outside a process is a concurrent driver, re-evaluated
  whenever its inputs change.
- A `process { … }` runs concurrently with everything else, while its own
  statements run in order. See [[Processes and Time]].

## Parameters

Parameters are fixed at elaboration, like VHDL generics:

```siox
entity Fifo<DEPTH: integer, W: integer> { … }
impl<DEPTH: integer, W: integer> Fifo<DEPTH, W> { … }
```

The `impl` repeats the binder: `impl<W: integer> Counter<W>` is the only
accepted spelling. An instance names its arguments: `Fifo<DEPTH = 16, W = 8>`.

## Instances

An instance is a `let` whose type is an entity. There are three ways to
connect its ports:

```siox
let a: Adder = { .a = x, .b = y, .sum = s };   // by name
let b: Adder = { x, y, s };                    // by declaration order
let c: Adder;                                  // after the declaration
c.a = x;
c.b = y;
s2 = c.sum;
```

Entities may be instantiated only at the top level of an `impl` or inside a
generate block, never inside a process, a `match` arm or a function
(`E-P020`). Hardware is built once, at elaboration, so a run-time condition
can't create it.

## Generate blocks

A `for` or `if` at the top level of an `impl` builds structure:

```siox
stages: for k in 0..3 {
    let s: Stage = { .d = chain[k], .q = chain[k + 1] };
}
tap: if DEBUG { let probe: Probe = { .x = x }; }
```

Ranges are **inclusive** and directional: `0..3` is 0, 1, 2, 3, and `3..0`
counts down. A label makes the block a scope in the hierarchy (`stages[2].s`),
in waveforms and in the debugger alike. Without a label, instances get
suffixed names (`s_0`, `s_1`, …).

## Views: directional bundles

A `struct` groups signals; a `view` gives each field a direction for one side
of a connection. Both sides share one net:

```siox
struct Stream { pub valid: Bit, pub ready: Bit, pub data: unsigned[8], }

view Source for Stream { valid out, ready in, data out }
view Sink for Stream { valid in, ready out, data in }

entity Producer { bus: Stream Source, value: unsigned[8] in, }
impl Producer {
    bus.valid = '1';
    bus.data = value;
}

entity Consumer { bus: Stream Sink, seen: unsigned[8] out, }
impl Consumer {
    bus.ready = '1';
    seen = bus.data;
}
```

A parent declares `let wire: Stream;` and connects `.bus = wire` on both
instances. Writing a field the view marks `in` is an error (`E-P004`).

## Tristate nets

An `inout` port of a type with a `Resolve` impl (such as `Logic`) may have
several drivers, combined by resolution as in VHDL's `std_logic`: a driver
writes `'Z'` to let go of the net. Several drivers on a type *without*
`Resolve` are an error (`E-P014`).

## Visibility

Module items, struct fields and inherent methods are private unless marked
`pub`. Entity ports and trait methods are interface members and need no
`pub`.

**Reference:** language spec sections
[3.1 to 3.3](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#31-entity-bodies-are-interface-only) (entities,
parameters) and [3.19](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#319-views-are-directional-roles-over-structs)
(views).
