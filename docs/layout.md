# Layout

Where each folder came from is in `SOURCE`.

| Folder | What it holds |
|---|---|
| `packs/<name>/` | the built packs: `theme.json`, `sprites.svg`, `scene.svg`, `icon.png` |
| `schemes/` | the colour schemes, one JSON file each (`src/lib.rs` lists each) |
| `legacy-board/<name>/` | the same themes in the older layout herdsman's board reads today, plus `terminal`; goes once drover's art moves (drover#1344) |
| `design/<name>/` | the source art and build scripts (`art.mjs`, `build.mjs`, the contrast and sprite gates) |
| `src/` | the crate |
| `tests/` | the gate tests |
| `fixtures/` | the gate tests' fixtures |
| `ci/` | the ratchet folders: duplication (`ci/ratchet/duplication.d/`) and test ratio (`ci/tests/ratio.d/`) |
| `docs/` | one page per area, plus the design and architecture records |
