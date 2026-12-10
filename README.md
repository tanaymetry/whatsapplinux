# WhatsAppLinux

A small native WhatsApp client for Linux, macOS, and Windows, written in Rust with egui. It links to your phone as a companion device through whatsapp-rust, keeps an encrypted local archive, and runs without a browser engine.

## Install (no clone needed)

You need the Rust toolchain (see `rust-toolchain.toml`). Then:

```sh
# Linux, macOS, and Windows
cargo install --git https://github.com/tanaymetry/whatsapplinux.git whatsapplinux
```

This builds and installs `whatsapplinux` into `~/.cargo/bin` (or
`%USERPROFILE%\.cargo\bin` on Windows). Run it with `whatsapplinux`.

### Platform dependencies

- **Linux**: `libasound2-dev`, `libpipewire-0.3-dev`, `clang`, `libclang-dev`
- **macOS**: nothing extra beyond the Rust toolchain
- **Windows**: nothing extra beyond the Rust toolchain

## Build from source (alternative)

```sh
git clone https://github.com/tanaymetry/whatsapplinux.git
cd whatsapplinux
cargo build --release
```

The binary is `target/release/whatsapplinux`.

## Link your phone

1. Open the app. It shows a QR code.
2. On your phone, open WhatsApp → Settings → Linked devices → Link a device, and scan the code.
3. Your recent chats arrive from the phone.

WhatsApp is a trademark of WhatsApp LLC. This is an unofficial client and is not affiliated with WhatsApp or Meta. Use it at your own risk.

Licensed under the MIT License.
