# Functions and Traits

## Functions

```siox
fn clamp(x: integer, low: integer, high: integer) -> integer {
    if x < low { return low; }
    if x > high { return high; }
    return x;
}
```

A function is pure: it computes a value from its arguments. Its body is
sequential, like a process, and it may use `let`, `if`, `for`, `match` and
`return`. Called from hardware, it becomes combinational logic; called from a
testbench, it runs. A function without a result is a procedure, used as a
statement. Recursion works: a testbench runs it, and in hardware the depth must
be known at elaboration.

Large functions are shared rather than copied at every call;
`#[inline(always)]` and `#[inline(never)]` override that choice for
simulation speed.

## Methods

```siox
struct Point { pub x: integer, pub y: integer, }

impl Point {
    pub fn swap(self) -> Point { return Point { .x = self.y, .y = self.x }; }
    pub fn origin() -> Point { return Point { .x = 0, .y = 0 }; }
}

// p.swap(); Point::origin()
```

A method takes `self`; an associated function doesn't and is called through
the type with `::`. On a view, a method that writes `self.field` drives that
field of the bundle, and the view's directions are checked.

## Traits

Traits are compile-time contracts, as in Rust, with no dynamic dispatch:

```siox
trait Shape {
    fn area(self) -> real;
    fn describe(self) -> integer { return 0; }   // a default method
}

struct Square { pub side: real, }

impl Shape for Square {
    fn area(self) -> real { return self.side * self.side; }
}
```

The standard operators, comparisons and conversions are traits too: `Add`,
`Eq`, `Ord`, `From`, `Display` and others (see [[Expressions and Operators]]).

## Generics

```siox
fn larger<T: Ord<T>>(a: T, b: T) -> T {
    if a > b { return a; }
    return b;
}

struct Pair<A, B> { pub first: A, pub second: B, }
```

Type parameters take trait bounds, written inline or in a `where` clause.
Integer parameters (`<W: integer>`) size types: `unsigned[W]`. Each set of
arguments is checked separately when it's used.

**Reference:** language spec sections
[3.20](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#320-traits-are-compile-time-contracts) and
[3.25](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#325-operator-traits-rust-style).
