# Installation

## Requirements

- macOS 14 or later on Apple Silicon
- [Rust](https://rustup.rs)
- Xcode Command Line Tools (`xcode-select --install`)

## Build

```sh
git clone https://github.com/zubrworks/mouseapp.git
cd mouseapp
scripts/bundle.sh
```

This creates `dist/Mouse.app`. Copy it to `/Applications` and open it.

## Permissions

On first start, allow **MouseAgent** in System Settings → Privacy & Security:

- **Input Monitoring** – reads the mouse.
- **Accessibility** – sends shortcuts for button actions and adjusts scrolling.

The settings app itself needs no permissions. The grants stay after
rebuilding with `scripts/bundle.sh`.

## Updating

Quit Mouse, replace Mouse.app and open it. If an older MouseAgent is still
running, the app asks it to quit and starts its own; the settings stay. If
the old one does not quit, Settings → General shows it: stop it there and
start the driver again.

## Logi Options+

Quit Logi Options+ before using Mouse: only one program can control the
mouse, and Options+ overwrites the settings.

## Launch at login

Settings → General → **Launch at login**. Takes effect at the next login.
