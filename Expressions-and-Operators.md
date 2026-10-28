# Expressions and Operators

## Three sigils, one job each

| Sigil | For | Examples |
| --- | --- | --- |
| `.` | values: fields and method calls | `pkt.data`, `clk.rising()` |
| `::` | types and modules: paths, variants, associated items | `std::logic::Bit`, `State::Idle` |
| `'` | system and metadata attributes, read like VHDL's | `x'event`, `v'length`, `v'high` |

## Operators

| Kind | Operators |
| --- | --- |
| arithmetic | `+ - * / %`, unary `-` |
| shifts | `<< >>` (arithmetic on `signed`) |
| comparison | `== != < <= > >=`, returning `Bool` |
| logic | `and or xor not nand nor xnor`, bitwise on vectors |
| concatenation | `{ hi, lo }`, also as an assignment target |

Every operator is a trait in `core::ops`, the way Rust does it, so std defines
the logic and vector operators in siox source and your own types can have
them:

```siox
struct Money { pub cents: integer, }

impl Add<Money, Money> for Money {
    fn add(self, rhs: Money) -> Money {
        return Money { .cents = self.cents + rhs.cents };
    }
}
// Money { .cents = 150 } + Money { .cents = 250 } has 400 cents
```

`Add<Rhs, Out>` names the right operand's type and the result's, so one type
can have several `+` overloads. Comparisons are `Eq<Rhs>` and `Ord<Rhs>`.
Any other symbol is a custom operator, declared with its precedence through
`CustomOperator<"sym", Rhs, Out>`.

## Widths and mixed numbers

- Arithmetic keeps the operand width: `a + b` on two `unsigned[8]` is an
  `unsigned[8]` that wraps. Widen first with `resize` to keep the carry.
- A literal adopts the type beside it: `v + 1` is the same vector type.
- Mixed numbers promote up the ladder `integer` → `unsigned`/`signed` →
  fixed → float → `real`, so `r * 2` with `r: real` is a `real`.
- `integer` and `natural` never mix without a conversion (see [[Types]]).

## Conditions

`if` and `assert!` take a `Bool`, a `Bit` (`'1'` is true), or
anything else that implements the `Condition` trait. A `Logic` value isn't a
condition; compare it (`l == '1'`) so a metavalue can't pass silently.

## `if` and `match` as expressions

```siox
let lower: integer = if a < b { a } else { b };

let class: integer = match opcode {
    "00------" => 0,          // a bit pattern; - is a don't-care bit
    x"A?" => 1,               // ? masks a whole nibble
    _ => 2,
};

match (valid, ready) {       // several values at once
    ('1', '1') => { … }
    _ => { … }
}
```

Patterns can also be enum variants, `Logic` characters (`'Z'`), numeric
ranges (`0..9`) and tuples. A guarded division (`if d != 0 { n / d } else
{ 0 }`) never fails, because the arm that isn't taken isn't evaluated.

**Reference:** language spec sections
[3.16](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#316-digital-conditions),
[3.22](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#322-pattern-matching-supports-digital-values),
[3.25](https://github.com/Siox-lang/siox-paper/blob/main/docs/language.md#325-operator-traits-rust-style).
