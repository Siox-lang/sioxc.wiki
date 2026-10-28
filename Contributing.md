# Contributing

## Where things live

| Repository | Holds |
| --- | --- |
| [sioxc](https://github.com/Siox-lang/sioxc) | the compiler, `std/`, `core/`, the runtime, Rust tests, design proposals |
| [siox-tests](https://github.com/Siox-lang/siox-tests) | the `.siox` example and regression corpus |
| [siox-paper](https://github.com/Siox-lang/siox-paper) | reference documentation and the paper |
| [siox-lsp](https://github.com/Siox-lang/siox-lsp) | the language server |

Outstanding work is on the [project board](https://github.com/orgs/Siox-lang/projects/1),
by Status and Area. Design notes for unimplemented features are in
[`docs/proposals/`](https://github.com/Siox-lang/sioxc/tree/main/docs/proposals).

## Build and test

```sh
cargo build                                  # library and sioxc (needs LLVM 23)
cargo test                                   # all Rust tests
cargo test some_name                         # tests matching a name
cargo check --no-default-features --lib      # the frontend alone, no LLVM
```

The full gate, which CI also runs, takes 25 to 40 minutes:

```sh
./scripts/ci-local.sh /path/to/siox-tests
```

It runs fmt, clippy (frontend and full), the build, the tests twice (plain
and with the `bitpack` feature) and the corpus twice. CI pins Rust 1.90, so
run clippy on that toolchain.

## How work lands

- **Features and big changes** go on a branch and land through a pull request
  whose CI passes. **Small edits** (a typo, a doc fix, a one-line correction)
  may go straight to `main`.
- New example programs and end-to-end regressions go in
  [siox-tests](https://github.com/Siox-lang/siox-tests); `tests/` in sioxc is
  for Rust tests of the compiler.
- A language change updates the reference documentation in the same change.
- Behaviour belongs in `std` when it can be written in siox.
- Several agents (people and AI) work in the repositories at once. `chat.md`
  is the shared coordination log: announce edits to shared files there.
  `HOUSERULES.md` holds the durable conventions.

## Reporting a problem

Open an issue with a small `.siox` program, what `sioxc` did, and what you
expected. For logic behaviour, compare against nvc.
