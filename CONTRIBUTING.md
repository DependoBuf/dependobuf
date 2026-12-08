# Contributing to DependoBuf

## Build

You need:

- Rust, the version in `rust-toolchain.toml`
- `rustfmt`
- `clippy`

If you use [rustup](https://rustup.rs), it installs all of them the first time
you run `cargo` in the repository.

To build all crates with all features, run:

```sh
cargo build --all-targets --all-features
```

To check the build, compile one of the example schemas to Rust. The output
goes to `target/example/`, which Git ignores:

```sh
mkdir -p target/example
cargo run -p dbuf --features all -- compile \
    --file dbuf-core/tests/elaboration/correct_dbufs/dependent_messages.dbuf \
    --path target/example --output rust
```

### macOS: linker failure

On macOS, the linker can fail because some generated symbol names are
too long. One of the fixes is to set the v0 symbol mangling scheme, as
it is done in `.cargo/config.toml`.

If you set the `RUSTFLAGS` environment variable, Cargo ignores the
`rustflags` in `.cargo/config.toml`. Then add `-C symbol-mangling-version=v0`
to `RUSTFLAGS`.

## Feature flags

Each subcommand and each code generator of the `dbuf` binary has a Cargo
feature:

| Feature | Enables | Dependency |
| --- | --- | --- |
| *(default)* | Parser and type checker only | `dbuf-core` |
| `format` | `dbuf format` | `dbuf-format` |
| `lsp` | `dbuf lsp` | `dbuf-lsp` |
| `rust` / `kotlin` / `swift` | That `--output` language for `dbuf compile` | `dbuf-gen` with the same feature |
| `all` | All of the features above | |

Code that a feature controls must build successfully even when only that
feature is enabled. Clippy must also show no warnings in this
configuration. The CI builds each feature separately. Thus, a missing
`#[cfg(feature = ...)]` causes a CI failure, even when the build with
`--all-features` is correct. An import that only one feature uses causes
the same failure.

## CI checks on your computer

In the CI (`.github/workflows/code_check.yml`), each warning causes a
failure. The Clippy `pedantic` group applies to all of the workspace. Refer to
`[workspace.lints]` in `Cargo.toml`.

Before you push, run these commands:

```sh
cargo fmt --check
cargo lint
cargo test --all-targets --all-features
```

`cargo lint` is an alias from `.cargo/config.toml`. It runs Clippy on all
targets and features, and makes each warning an error.

If you change code that a feature controls, also check that feature alone.
For example:

```sh
cargo clippy --no-default-features --features lsp -p dbuf -p dbuf-lsp -- -D warnings
cargo clippy --no-default-features --features kotlin -p dbuf -p dbuf-gen -- -D warnings
```

For the full list, refer to the `feature-specific-checks` matrix in the
workflow.

## Tests

### Snapshot tests (insta)

Many tests in `dbuf-core` and `dbuf-lsp` use [insta](https://insta.rs)
snapshots. The snapshots are in `snapshots/` folders adjacent to the tests.
If you change the output intentionally, do these steps:

```sh
cargo install cargo-insta     # only one time
cargo insta test --all-features
cargo insta review            # accept or reject each change
```

Do not edit `.snap` files manually. Examine the changes in
`cargo insta review`. Commit the accepted snapshots together with your change.

### Schema fixtures

The type checker tests use `.dbuf` fixtures. The tests find the fixtures with
a glob pattern:

- `dbuf-core/tests/elaboration/correct_dbufs/`: the type checker must accept
  these schemas.
- `dbuf-core/tests/elaboration/incorrect_dbufs/`: the type checker must reject
  these schemas.
- `dbuf-core/tests/parsing/`: parser fixtures. Some of these fixtures are
  partially correct. They test the error recovery.

To add a test case, put a new `.dbuf` file in the correct folder. It is not
necessary to register the file.

If you repair a bug where the checker accepts an incorrect schema, add that
schema to `incorrect_dbufs/`. This test prevents the same bug in the future.
If you repair a bug where the checker rejects a correct schema, add that
schema to `correct_dbufs/`.

### Code generator tests

The tests in `dbuf-gen/tests/<language>/` compare the generated code with the
expected output in `canon/`. For Rust, there are also semantics tests. These
tests compile the generated code with `dbuf-rust-runtime` and run it.

## Branches

`main` is the only long-lived branch. It must always build and pass CI.
Nobody pushes to it directly; all changes go in through pull requests.

Create a branch from `main` for each issue, and name it
`<issue>-<short-description>`, for example `97-shadowing-in-match`.

Maintainers push branches to this repository. Other contributors push to
a fork. Keep each branch short-lived. Split a large feature into several
small pull requests, and track them as sub-issues of one parent issue.
GitHub deletes the branch after the merge.

## Pull requests

- Keep each pull request to one change. Split unrelated fixes and refactors
  into separate pull requests.
- Link the issue in the description with `Closes #N`, so GitHub closes it
  when the pull request is merged.
- Run the commands in [CI checks on your computer](#ci-checks-on-your-computer)
  before you ask for a review.
- If you change the language (syntax, typing rules, semantics or wire format),
  open a design proposal issue first and wait for the maintainers to accept
  it before you write the code.
- The maintainers squash-merge pull requests. The pull request title becomes
  the commit message on `main`, so make it a short summary of the change.

## License

When you contribute, you agree that the project's
[GPL-3.0 license](LICENSE) applies to your contribution.
