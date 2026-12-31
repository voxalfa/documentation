# Installation

The `voxalfa` command-line tool provides formatting, validation, and conversion to MIDI, MusicXML, SVG, and PDF.

## Prebuilt binaries

Prebuilt binaries for stable releases are published on the [releases page](https://github.com/voxalfa/voxalfa/releases):

| Platform            | Asset                         |
| ------------------- | ----------------------------- |
| Linux x86-64        | `voxalfa-linux-x86_64.tar.gz` |
| macOS Intel         | `voxalfa-macos-x86_64.tar.gz` |
| macOS Apple Silicon | `voxalfa-macos-arm64.tar.gz`  |
| Windows x86-64      | `voxalfa-windows-x86_64.zip`  |

Download and extract the binary for your platform, make it executable if necessary, and place it somewhere on your `PATH`.

Example on Linux:

```bash
tar -xzf voxalfa-linux-x86_64.tar.gz
chmod +x voxalfa
mv voxalfa ~/.local/bin/
voxalfa --version
```

Nightly builds tracking the `main` branch are also available under the [`nightly` release](https://github.com/voxalfa/voxalfa/releases/tag/nightly). They may contain unreleased changes, including breaking changes.

## Build from source

Voxalfa is a [Rust](https://rust-lang.org/) project, so you can build it from source with the Rust [toolchain](https://rustup.rs/).

```bash
git clone https://github.com/voxalfa/voxalfa.git
cd voxalfa
cargo install --path voxalfa-cli
```

Alternatively, build without installing:

```bash
cargo build --release -p voxalfa-cli
./target/release/voxalfa --help
```

## Verify the installation

```bash
voxalfa --version
voxalfa --help
```

## Command overview

| Command                                 | Description                                  |
| --------------------------------------- | -------------------------------------------- |
| `voxalfa check <files>`                 | Validate scores and print diagnostics.       |
| `voxalfa format <files>`                | Format scores in place.                      |
| `voxalfa format --check <files>`        | Check whether files are already formatted.   |
| `voxalfa header <file>`                 | Dump header metadata and parameters as JSON. |
| `voxalfa midi <files>`                  | Convert scores to MIDI files.                |
| `voxalfa xml <files>`                   | Convert scores to MusicXML files.            |
| `voxalfa svg <files>`                   | Render scores to SVG pages.                  |
| `voxalfa pdf <files>`                   | Render scores to PDF.                        |
| `voxalfa lyrics --voice <voice> <file>` | Extract the resolved lyrics for one voice.   |
| `voxalfa link <file> [--tokens <file>]` | Link tokenized lyrics to a score.            |

For example:

```bash
voxalfa check score.vfa
voxalfa midi score.vfa
voxalfa xml score.vfa -o score.xml
voxalfa svg score.vfa -o score.svg
voxalfa pdf score.vfa -o score.pdf
```

When no output path is given, the converter writes next to the source file using the matching extension.
