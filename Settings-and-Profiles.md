# Settings and Profiles

Most settings are available in the settings window. Everything can also be
edited as text files in `~/Library/Application Support/Mouse/`:

- `current.toml` – the settings in use.
- `config.toml` – UI language and the profile the current settings came from.
- `profiles/<name>.toml` – one file per profile.

Changes to `current.toml` are applied within a second, without a restart.
A full example with comments: [`config.example.toml`](../blob/main/config.example.toml).

The **Device** tab shows, read-only, the mouse name, serial number,
firmware and bootloader versions, battery, connection and the computers
paired with each Easy-Switch channel.

## Profiles

A profile is a template. Choosing one (in the menu bar menu or in
Settings → General) copies it into `current.toml`. Every change from the
settings window goes only to `current.toml` and stays after a restart.
Commands such as `mouse dpi` change only the mouse itself.

When the current settings differ from the profile, its name shows
"— modified". In Settings → General:

- **Save to Profile** – write the changes into the profile.
- **Save as New...** – keep them as a new profile.
- **Revert Profile** – go back to the profile's settings.

Switching to another profile (or deleting the active one) with unsaved
changes asks first. The built-in **Default** profile can be changed but not overwritten:
use Save as New... to keep the changes.

## Main settings

```toml
dpi = 1600                # pointer resolution

[smartshift]
threshold = 83            # speed that switches the wheel to free-spin, 1-255

[wheel]
hires = true              # high-resolution scrolling

[thumbwheel]
mode = "scroll"           # scroll, zoom, volume or tabs
invert = false
speed = 100               # percent, scroll mode only

[scroll]
direction = "standard"    # standard or natural (mouse wheel only)
speed = 100               # percent, 10-1000
smoothing = 0             # percent, 0-90 (not used with trackpad = true)
trackpad = false          # experimental: wheel scrolls like a trackpad
```

With `trackpad = true` (Settings > Scrolling > Wheel scrolling: Like a
trackpad) the wheel moves the page smoothly in pixels and glides on after a
fast spin; pressing Cmd, Ctrl or Option during the glide stops it.

Any key can be left out; a missing key leaves that setting untouched.

## Per-app settings

A section `[apps."<bundle id>"]` changes buttons and gestures only while that
app is in front. Everything not listed keeps the global value.

```toml
[apps."com.apple.Safari".buttons]
back = "desktop_left"
```

Find an app's bundle id with:

```sh
osascript -e 'id of app "Safari"'
```
