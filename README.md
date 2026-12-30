# XVC Core

The shared foundation of two native desktop programs by Asztra Systems, [Xvibecode](https://github.com/Asztra-Systems/Xvibecode) and [eXposition](https://github.com/Asztra-Systems/eXposition). It is one Cargo workspace with two Rust crates:

| Crate | What it is responsible for |
|---|---|
| `xvc-base` | Files and processes. It saves a file without losing what another program wrote to it meanwhile, moves files, puts them into the Recycle Bin, and ends a child process together with everything that process started. |
| `xvc-core` | The window, drawn with [Floem](https://github.com/lapce/floem). It starts the program and chooses the graphics, and has the palette, font, icons, buttons, menus and long lists, the edges of the window, and a work area whose tabs can be split and moved. |

`xvc-base` does not depend on Floem. Neither crate knows the programs that use it, and `crates/xvc-core/tests/borders.rs` checks that.

## Use

Take both crates from the same commit, and name it in full:

```toml
[dependencies]
xvc-base = { git = "https://github.com/Asztra-Systems/XVC-Core", rev = "<commit>" }
xvc-core = { git = "https://github.com/Asztra-Systems/XVC-Core", rev = "<commit>" }
```

- The interfaces are not stable yet and can change with any commit.
- A program that names Floem itself has to name the same revision as `crates/xvc-core/Cargo.toml`. Otherwise Cargo builds two of them, whose types do not match.
- The feature `disposable` of `xvc-base` is for tests. It confines every change of files to one folder and replaces the Recycle Bin with a stand-in. Leave it out of a program that you give to anyone.

## Build and test

Developed and tested on Windows 11 with the Visual Studio build tools for C++. `rust-toolchain.toml` selects the version of Rust.

```sh
cargo fmt --check
cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
cargo test --locked --workspace --all-features
```

## License

[Apache License 2.0](LICENSE). The font and the icons have licenses of their own, the SIL Open Font License 1.1 and the ISC License. A program built with `xvc-core` contains both and has to pass their terms on: see the [third-party notices](THIRD-PARTY-NOTICES.md).
