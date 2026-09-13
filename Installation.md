> **Status: Development**

VAM does not yet provide a stable production release.

## Current Development Build

VAM is built with Rust.

```bash
git clone https://github.com/Vsad-Laboratories/VAM.git
cd VAM
cargo build --release
```

Run the development binary:

```bash
./target/release/vam
```

Check the version:

```bash
./target/release/vam version
```

## Stable Installation

A native package installation method will be documented here when VAM reaches a releasable stage.

The intended long-term experience is expected to integrate naturally with Arch Linux package management.

## Requirements

Current development requires:

* Arch Linux or an Arch-compatible environment
* Rust toolchain
* Cargo
* Git
