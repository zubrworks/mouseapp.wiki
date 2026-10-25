# Buttons and Gestures

## Buttons

Buttons that can be changed: `back`, `forward`, `middle`, `smartshift`.

```toml
[buttons]
back = "back"
forward = "forward"
middle = "gestures"    # turns the button into a gesture button
```

## Gestures

Hold the gesture (thumb) button and move the mouse, or click it without
moving.

```toml
[gestures]
trackpad_swipe = false # experimental: switch desktops like a trackpad swipe
threshold = 50         # movement that counts as a gesture, 1-10000
click = "mission_control"
up = "mission_control"
down = "app_expose"
left = "desktop_left"
right = "desktop_right"
```

With `trackpad_swipe = true` (Settings > Gestures > Desktops like a
trackpad) and left / right set to `desktop_left` / `desktop_right`, the
desktop follows the mouse while the button is held; on release it moves on
or comes back, depending on distance and speed. Up / down with
`mission_control` / `app_expose` open through the Dock.

A button set to `"gestures"` gets its own section, e.g. `[gestures.middle]`,
with the same keys.

## Actions

| Action | What it does |
|---|---|
| `back`, `forward` | Browser back / forward |
| `mission_control`, `app_expose`, `launchpad`, `show_desktop` | System views (`launchpad` is shown as "Apps" in the settings window when the Mac has no Launchpad) |
| `desktop_left`, `desktop_right` | Previous / next desktop |
| `switch_app` | App switcher |
| `screenshot` | Screenshot |
| `volume_up`, `volume_down`, `mute` | Volume |
| `play_pause`, `next_track`, `prev_track` | Media |
| `copy`, `paste`, `undo`, `redo` | Editing |
| `middle_click` | Middle click |
| `shift_wheel_mode` | Toggle wheel between ratchet and free-spin |
| `gestures` | Buttons only: act as a gesture button |
| `shortcut:<keys>` | Any shortcut, e.g. `shortcut:cmd+shift+4` |

## Shortcuts

Modifiers: `cmd`, `shift`, `ctrl`, `alt` (or `opt`). Keys: letters, digits,
`f1`–`f12`, `return`, `tab`, `space`, `delete`, `esc`, arrow keys
(`left`, `right`, `up`, `down`) and the symbols `[` `]` `-` `=` `,` `.` `/`
`;` `'` `\` `` ` ``.
