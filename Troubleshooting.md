# Troubleshooting

## The mouse does not react to the settings

- Quit Logi Options+ – it overwrites the settings.
- Check that **MouseAgent** has Input Monitoring and Accessibility
  (System Settings → Privacy & Security), then restart Mouse.

## Restart

```sh
pkill -f mouse-bin; pkill -f mouse-agent; sleep 3; open /Applications/Mouse.app
```

"Quit" in the menu closes only the settings app; "Stop driver" stops the
daemon.

## Logs

- Daemon: `~/Library/Logs/Mouse/mouse.log`
- Settings app: `~/Library/Logs/Mouse/app.log`

More detail: run the daemon in a terminal with
`RUST_LOG=info cargo run -- run` (or `RUST_LOG=debug` for all mouse traffic).
