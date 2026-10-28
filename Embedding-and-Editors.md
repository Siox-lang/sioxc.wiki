# Embedding and Editors

## Editor support

The [siox-lsp](https://github.com/Siox-lang/siox-lsp) language server speaks
LSP over stdin/stdout:

```sh
git clone https://github.com/Siox-lang/siox-lsp
cargo build --manifest-path siox-lsp/Cargo.toml
siox-lsp/target/debug/siox-lsp --stdio --std /path/to/sioxc/std
```

Point your editor's `siox` language at that command. It gives live
diagnostics, go-to-definition, references, rename, hover, completion,
signature help, semantic highlighting, symbols, quick fixes and formatting.

## The compiler as a library

Tools compile through `siox::compiler` rather than calling passes one by one.
A frontend-only tool can leave LLVM out:

```toml
[dependencies]
siox = { git = "https://github.com/Siox-lang/sioxc", default-features = false }
```

```rust
use siox::compiler::{CompileRequest, Compiler, Emit, SourceInput};

let compiler = Compiler::new("/path/to/sioxc/std");
let request = CompileRequest::new(
    SourceInput::memory("/workspace/design.siox", editor_text),
    Emit::Metadata,
);
let compilation = compiler.compile(request);

for diagnostic in compilation.diagnostics() {
    // diagnostic.primary is a span; compilation.sources maps it to lines.
}
```

- `SourceInput::path` reads a file; `SourceInput::memory` compiles unsaved
  text under its document path.
- `Emit` picks the product: `Metadata`, `Tokens`, `Ast`, `Tree`, `Ir`,
  `Source` (formatted), `LlvmIr`, `Object` or `TestExecutable`. The last
  three need the `llvm` feature.
- `CompileRequest` also takes `with_output`, `with_debug`,
  `with_lint_levels` and `with_link` (objects for a test executable).
- A `Compilation` keeps every product it reached (the source map, modules,
  `Resolved`, `Typed`, `Hierarchy`, `Design`) even when later stages
  report errors, and it never prints or runs anything.

### Macro expansions

`Compilation::macro_expansions` lists every macro call the compilation
expanded, so an editor can show generated code apart from what you wrote.
Each entry gives the macro, its declaration and call spans, the expanded
text, and `parent`/`depth` for calls written inside another macro's body.

**Reference:** [interoperability](https://github.com/Siox-lang/siox-paper/blob/main/docs/interoperability.md#editor-support-siox-lsp).
