# Elixir Font Discovery

Elixir Font Discovery resolves installed fonts through the host operating
system and returns standalone OpenType or TrueType font bytes.

- Linux uses Fontconfig.
- macOS uses CoreText.
- Windows uses DirectWrite.

## Installation

Add `elixir_font_discovery` to your dependencies:

```elixir
def deps do
  [
    {:elixir_font_discovery, "~> 0.2.1"}
  ]
end
```

The package requires Elixir 1.19 or later. It downloads a verified NIF 2.15
binary for Linux with glibc and macOS on x86_64 or ARM64, and for Windows on
x86_64 with GNU or MSVC. These builds need no Rust toolchain. Linux needs
Fontconfig, FreeType and installed fonts at runtime.

## Usage

Resolve the operating system's regular sans-serif face:

```elixir
{:ok, font} = ElixirFontDiscovery.resolve("sans-serif")

font.family
font.weight
font.style
font.data
```

Request the closest installed bold italic face:

```elixir
{:ok, font} = ElixirFontDiscovery.resolve("Inter", 700, :italic)
```

Named families return `{:error, :not_found}` when the operating system cannot
resolve them. Generic names supported by the library are `sans-serif`,
`system-ui`, `serif`, and `monospace`.

Platform service, font loading, file access, and malformed installed-font
failures return `{:error, :unavailable}` rather than reporting the family as
missing.

`system-ui` tries platform user-interface families before the generic
sans-serif fallback. This includes Segoe UI on Windows, Apple system families
such as Helvetica Neue on macOS, and the standard Fontconfig UI candidates on
Linux.

The returned data always describes a static font face. Variable OpenType fonts
return `{:error, :unsupported_font}` because copying their underlying file does
not apply the variation coordinates selected by the operating system.

## Building from source

Source builds require Rust 1.91 or later. Linux also needs a C toolchain,
pkg-config and the Fontconfig and FreeType development headers.

There are no precompiled musl binaries. We tested a source build on Alpine
3.24 x86_64 with Alpine's Rust packages. To build from source in an application,
add `{:rustler, "~> 0.38.0"}` to its dependencies and set
`ELIXIR_FONT_DISCOVERY_BUILD=true` before compiling.

To run the tests from this repository:

```sh
mise install
ELIXIR_FONT_DISCOVERY_BUILD=true mix deps.get
ELIXIR_FONT_DISCOVERY_BUILD=true mix test
cargo test --manifest-path native/elixir_font_discovery/Cargo.toml
cargo fmt --manifest-path native/elixir_font_discovery/Cargo.toml -- --check
cargo clippy --manifest-path native/elixir_font_discovery/Cargo.toml --all-targets -- -D warnings
```

## Releasing

1. Update the version in `mix.exs`, the Rust crate, and `CHANGELOG.md`.
2. Commit and push the release.
3. Tag it as `vVERSION` and push the tag.
4. Wait for the precompiled-NIF workflow to attach every target to the GitHub
   release.
5. Generate the checksum manifest:

   ```sh
   mix rustler_precompiled.download ElixirFontDiscovery.Native --all --print
   ```

6. Commit `checksum-Elixir.ElixirFontDiscovery.Native.exs`.
7. Confirm the package contents with `mix hex.build --unpack`.
8. Publish to Hex with `mix hex.publish`.

## Licence

Elixir Font Discovery is released under the MIT License.
