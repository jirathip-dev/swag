# The crate

`swag` is a Rust crate with its data compiled in and no runtime dependency:

- `swag::schemes()`: each scheme's name and its JSON text, from `schemes/`
- `swag::packs()`: each pack's name and its files as bytes (`theme.json`, `sprites.svg`, `scene.svg`, `icon.png`),
  from `packs/`

It hands out names, text and bytes, never blocks' types, so an app parses them with the blocks it already pins.

## Pinning it

An app's server pins swag beside blocks, each by `rev`:

```toml
[dependencies]
blocks = { git = "https://github.com/jirathip-dev/blocks", rev = "<sha>" }
swag = { git = "https://github.com/jirathip-dev/swag", rev = "<sha>" }
```

blocks is only a dev-dependency here (for the gate tests), so the two pins can never clash.
