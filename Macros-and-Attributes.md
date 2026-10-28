# Macros and Attributes

## Macros

siox macros follow Rust's declarative macros: an item with typed fragments,
called with `!`:

```siox
macro twice($x: expr) { $x + $x }
macro check($c: expr) { assert!($c); }
macro check($c: expr, $m: expr) { assert!($c, $m); }   // a second form, picked by arity
macro probe($name: ident, $ty: type) { let $name: $ty; }

macro all($cs: expr...) { for macro $c in $cs { assert!($c); } }
```

- **Fragment kinds:** `expr`, `ident`, `type`, `path`, `stmt`, `item`,
  and `tokens` (anything balanced). An `expr` substitutes as one operand,
  so `$x * 2` with `$x = a + b` means `(a + b) * 2`.
- **Repetition:** a last parameter `$xs: expr...` takes the rest of the
  arguments; `for macro $x in $xs { … }` expands once per argument.
- **Hygiene:** a name a macro body declares can't clash with the caller's, and
  the body resolves names where the macro is declared.
- `pub macro` exports a macro; import it with `use` like any item.

Built-in macros include `assert!`, `print!`, `warn!`, `error!` and
`write!`. `sioxc --emit expanded` shows a file after expansion.

## Directives: `#[…]`

`#[…]` is only for compiler directives:

| Directive | Effect |
| --- | --- |
| `#[test]` | marks a testbench entity (see [[Testbenches]]) |
| `#[allow(lint)]`, `#[warn(…)]`, `#[deny(…)]`, `#[forbid(…)]` | lint levels for an item |
| `#[inline(always)]`, `#[inline(never)]` | sharing of a function's body |

The command line sets the same levels with `-A`, `-W`, `-D` and `-F`;
`-D warnings` turns every warning into an error. Lints include
`possible_latch`, `unused_signal`, `combinational_loop`,
`non_exhaustive_match` and `undriven_output`.

## Metadata attributes: `attr`

Metadata is declared, bound and read, VHDL-style:

```siox
attr width_hint: integer for entity = 0;     // declare, with a default
attr width_hint for Shifter = 4;             // bind it on one item
// Shifter'width_hint is 4
```

Metadata never changes what a design does; tools read it. std declares a
small base set in `std::attrs`, such as `keep`, `top` and `clock`.

## System attributes

Built-in attributes describe values: `x'event` and `x'old` (see
[[Processes and Time]]), and for arrays and ranges `'length`, `'left`,
`'right`, `'high`, `'low` and `'ascending`.

**Reference:** language spec sections
[3.5](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#35-attr-declares-binds-and-reads-metadata),
[3.5a](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#35a-lint-levels),
[3.9](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#39-digital-system-attributes-exist-on-every-digitaldiscrete-value) and
[3.30](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#330-macros).
