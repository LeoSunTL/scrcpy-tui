# scrcpy-tui

A keyboard-driven TUI companion for [scrcpy](https://github.com/Genymobile/scrcpy).

Scrcpy handles the screen mirror; scrcpy-tui handles everything else — connection management, device operations, file transfer, and ad-hoc commands. Pick a device from your device book, scrcpy launches with your saved flags, work with companion tools alongside the mirror, close scrcpy when done. One flow, one tool.

**Status:** In development.

## Features (planned)

- Device book with saved aliases and scrcpy flag presets
- USB device auto-detection on startup
- Scrcpy launch with per-device saved flags
- Lazygit-style persistent split layout
- Dual-panel file explorer (host + device)
- APK install from host
- Vim-style `:` command mode
- Configurable keybindings
- No-auto-actions principle — the user is always the operator

## Requirements

- [Rust](https://www.rust-lang.org/) 1.86.0+ (MSRV)
- [scrcpy](https://github.com/Genymobile/scrcpy) installed and in PATH
- [adb](https://developer.android.com/tools/releases/platform-tools) installed and in PATH

## Development

This project uses the [BMad Method](https://github.com/bmadcode/BMAD-METHOD) for structured development. Planning artifacts are in `_bmad-output/`.

```bash
cargo build
cargo run
```

## License

TBD
