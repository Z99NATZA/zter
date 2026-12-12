# zter

```text
- Project created at 2026-08-24
- Developed on Ubuntu
```

<p>
  <img src="docs/images/preview_01.png" alt="Terminal preview 01" width="49%">
  <img src="docs/images/preview_02.png" alt="Terminal preview 02" width="49%">
  <img src="docs/images/preview_03.png" alt="Terminal preview 03" width="49%">
  <img src="docs/images/preview_04.png" alt="Terminal preview 04" width="49%">
</p>

## Installation

```bash
# Rust/Cargo
sudo apt install curl
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

# Ubuntu dependencies 
sudo apt install build-essential pkg-config libgtk-4-dev libvte-2.91-gtk4-dev

```

## Run [More](docs/run.md)

```bash
# Clone
git clone https://github.com/Z99NATZA/zter.git
cd zter

# Run
cargo run
```

## (Optional)

```bash
# Apply current settings
cargo run -- settings apply
cargo run -- settings reload

# Standalone
cargo run -- -s

# Version
cargo run -- -v
```

## Documentation

[Settings](docs/settings.md)

[Shortcuts](docs/shortcut.md)

## LICENSE
MIT [LICENSE](LICENSE)
