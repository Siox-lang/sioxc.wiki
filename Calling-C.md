# Calling C

A design or testbench can call C functions declared in an `extern "C"` block.
The calls compile to native calls; nothing is interpreted.

```siox
use std::ffi::{c_int, c_double};

extern "C" {
    fn labs(x: integer) -> integer;
    fn ilogb(x: c_double) -> c_int;
}
```

## Linking

A test executable already links the C library and the math library, so
functions such as `labs`, `sin` or `memcpy` resolve on their own. Link your
own C code with `--link`:

```console
$ clang -c model.c -o model.o
$ sioxc --test model_test.siox --link model.o -o model-tests
```

`--link` takes object files and libraries and may be repeated. A design
compiled to an object, without `--test`, leaves C symbols for whoever links it.

## Scalars

| siox type | C type |
| --- | --- |
| `integer` | `int64_t` |
| `natural` | `uint64_t` |
| `real` | `double` |
| `unsigned[N]`, `signed[N]` (N ≤ 64) | a 64-bit word |
| `std::ffi::c_int`, `c_uint`, `c_short`, `c_uchar`, … | `int`, `unsigned`, `short`, `unsigned char`, … at their real widths |
| `std::ffi::c_long`, `c_ulong` | the host's `long` (64 bits on Linux and macOS, 32 on Windows) |
| `std::ffi::c_float` | `float` |

Declare a function with the `std::ffi` type wherever its prototype has
`int`, `float` and so on: a narrower C result read as a 64-bit word would
have garbage in its upper bits.

Calls with scalar arguments and results work in hardware too, as
combinational logic.

## `void` functions

A function declared without a result is C `void`. Call it as a statement in a
testbench (or in a function a testbench calls); calls run in statement order:

```siox
extern "C" { fn srand(seed: integer); fn rand() -> integer; }
// srand(7); let a: integer = rand();
```

Hardware has no place to order a side effect, so calling one from hardware,
directly or through other functions, is an error.

## Structs and arrays

A struct or fixed array of C scalars is passed **by pointer**, to a copy laid
out as C would lay it out (natural alignment, zeroed padding). A local
variable passed this way receives whatever C writes through the pointer, so
it works as an out-parameter:

```siox
use std::ffi::{c_int, c_double};

struct TimeVal { pub sec: integer, pub usec: integer, }

extern "C" {
    fn frexp(x: c_double, exponent: c_int[1]) -> c_double;   // int *exponent
    fn gettimeofday(tv: TimeVal, zone: natural) -> c_int;    // struct timeval *
}

// let e: c_int[1] = [0];
// let m: real = frexp(8.0, e);        m is 0.5 and e[0] is 4
```

A struct or array can also be returned by value; the call follows the host's
struct-return rules (x86-64 System V or AArch64). A packed value wider than 64
bits crosses as little-endian 64-bit words, so an `unsigned[128]` matches C's
`unsigned __int128`. These calls are testbench-only.

## Opaque pointers

A pointer that siox only holds, such as a `FILE *` or a C model's context, is
a `std::ffi::Handle`. It crosses as the pointer itself; siox can store it,
pass it back, compare it and test it, and C creates and frees what it points
at:

```siox
use std::ffi::{c_int, Handle};

extern "C" {
    fn tmpfile() -> Handle;
    fn fputc(c: c_int, file: Handle) -> c_int;
    fn fclose(file: Handle) -> c_int;
}

// let file: Handle = tmpfile();
// assert!(not file.is_null(), "opened");
```

## Not supported

Generic declarations, `Char`, enums inside structs, and other pointer
patterns (a pointer to a pointer, a callback) have no mapping yet. Wrap such
an API in a small C adapter that takes and returns the types above.

**Reference:** [interoperability](https://github.com/Siox-lang/siox-paper/blob/main/docs/interoperability.md#foreign-functions-extern-c).
