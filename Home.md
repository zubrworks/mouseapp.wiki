# Mouse

A lightweight macOS driver for the Logitech MX Master 3S, written in Rust.
No account, no network access, no telemetry, near-zero idle CPU.

Mouse has two parts:

- **Mouse** – menu bar icon and settings window.
- **MouseAgent** – background daemon that talks to the mouse and applies
  the settings. It keeps running when the settings window is closed.

## Pages

- [[Installation]]
- [[Settings and Profiles]]
- [[Buttons and Gestures]]
- [[Command Line]]
- [[Troubleshooting]]
- [[Contributing]]
