# Contributing

Before sending changes: `cargo build`, `cargo clippy`, `cargo test`.
Code, comments and texts are in English; text shown to users goes through
`t!("key")`.

## Add a language

1. Copy `locales/en.yml` to `locales/<code>.yml` (e.g. `de.yml`).
2. Translate the values; keep the keys and `%{placeholders}`.
3. Add the file to the `include_str!` list next to `i18n!` in `src/main.rs`.
4. Check it: `cargo run -- --lang <code> info`.

## Add a mouse model

1. Copy `src/devices/mx_master_3s.rs` to `src/devices/<model>.rs` and edit
   the values (name, product IDs, buttons, DPI range).
2. Register it in `src/devices/mod.rs`.
3. Add new button names to `locales/en.yml` (and the other languages).
4. Check it: `cargo run -- info` shows `Model: <name>`.
