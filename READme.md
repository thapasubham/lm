# lm

Minimal freestanding Rust kernel for x86_64.

## Setup

```sh
rustup override set nightly
rustup component add llvm-tools-preview rust-src
cargo install bootimage
```

## Build

```sh
cargo bootimage --target x86_64-lm.json
```

## Run

```sh
qemu-system-x86_64 -drive format=raw,file=target/x86_64-lm/debug/bootimage-lm.bin
```
### Resources I used to learn

- https://os.phil-opp.com/freestanding-rust-binary/
