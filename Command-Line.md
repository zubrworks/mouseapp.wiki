# Command Line

From the source folder, run `cargo run -- <command>`:

| Command | What it does |
|---|---|
| `list` | Detected Logitech devices |
| `info` | Model, firmware, serial number, battery, Easy-Switch channels and features of the mouse |
| `dpi [value]` | Show or set DPI |
| `smartshift [free\|1-255]` | Show or set SmartShift |
| `wheel [--hires on\|off] [--ratchet on\|off]` | Scroll wheel options |
| `thumbwheel [--invert on\|off] [--divert on\|off]` | Thumb wheel options |
| `host [channel]` | Show or switch the Easy-Switch channel |
| `test-action <name>` | Run one action, e.g. `mission_control` |
| `buttons` | Run buttons and gestures until Ctrl-C |
| `scroll` | Apply scroll settings until Ctrl-C |
| `run` | Run the daemon in the terminal |

`--lang <code>` changes the language for one run.

The terminal app needs Input Monitoring (and Accessibility for `buttons`,
`scroll` and `test-action`). Stop the daemon first, or it may overwrite
the changes.
