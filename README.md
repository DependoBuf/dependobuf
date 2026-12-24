# DependoBuf

[![Code checks](https://github.com/DependoBuf/dependobuf/actions/workflows/code_check.yml/badge.svg)](https://github.com/DependoBuf/dependobuf/actions/workflows/code_check.yml)

DependoBuf (DBuf) is a data serialization format for highly structured data.
You write a schema for your data, and DBuf generates code for several
programming languages, the same way Protocol Buffers does.

DBuf schemas have dependent types. A type can take values as parameters, and
the compiler checks them. Checks that you usually write by hand as validation
code become part of the schema.

> [!WARNING]
> The language is in early development. The syntax and the generated code can
> still change in incompatible ways.

The language guide is at [dependobuf.github.io](https://dependobuf.github.io).

## Example

```dbuf
message IntDep (n Int) {}

message Pair (x Int) (y Int) {}

// The types of `p` and `sum` depend on the values of `x` and `y`.
message UsePair (x Int) (y Int) {
    p Pair x y;
    sum IntDep (x + y);
}

// The enum selects its constructors with pattern matching on its dependencies.
enum IntBranch (n Int) {
    0 => {
        ZeroCase {}
    }
    * => {
        NonZeroCase {
            s String;
        }
    }
}
```

More examples are in
[`dbuf-core/tests/elaboration/correct_dbufs`](dbuf-core/tests/elaboration/correct_dbufs).

## Build and run

You need [rustup](https://rustup.rs). It installs the Rust version from
`rust-toolchain.toml` when you first run `cargo` in the repository.

```sh
git clone https://github.com/DependoBuf/dependobuf.git
cd dependobuf

# Generate Rust, Kotlin and Swift code from a schema
cargo run -p dbuf --features all -- compile --file schema.dbuf --path out/ --output rust kotlin swift

# Format schemas in place (to only check the format, add --check)
cargo run -p dbuf --features all -- format schema.dbuf

# Start the language server (stdio)
cargo run -p dbuf --features all -- lsp
```

Each subcommand and each code generator has a Cargo feature: `format`, `lsp`,
`rust`, `kotlin` and `swift`. The `all` feature enables all of them. The
default build only parses and type-checks schemas.

## Editor support

The [VS Code extension](https://marketplace.visualstudio.com/items?itemName=DependoBuf.dependobuf)
adds syntax highlighting and connects to `dbuf lsp`. Its source is in
[DependoBuf/vscode-dependobuf](https://github.com/DependoBuf/vscode-dependobuf).

## Repository layout

| Crate | Path | Description |
| --- | --- | --- |
| `dbuf` | [`dbuf/`](dbuf) | Command-line tool: `compile`, `format`, `lsp` |
| `dbuf-core` | [`dbuf-core/`](dbuf-core) | Lexer, parser (CST → AST) and type checker (elaborator) |
| `dbuf-gen` | [`dbuf-gen/`](dbuf-gen) | Code generators for Rust, Kotlin and Swift |
| `dbuf-format` | [`dbuf-format/`](dbuf-format) | Schema formatter |
| `dbuf-lsp` | [`dbuf-lsp/`](dbuf-lsp) | Language server: diagnostics, navigation, completion, code actions |
| `dbuf-rust-runtime` | [`runtime/dbuf-rust-runtime/`](runtime/dbuf-rust-runtime) | Runtime library for the generated Rust code |

## Contributing

Contributions are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to
build and test the project. To change the language, first write a
[design proposal](https://github.com/DependoBuf/dependobuf/issues/new?template=design_proposal.yml).

## License

DependoBuf is licensed under the [GNU General Public License v3.0](LICENSE).
