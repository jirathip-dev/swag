# The two issues that replace "Still to do"

The README's "Still to do" section is a to-do list in a file: every PR that finishes or finds work edits it (#8 and
#14 did). Its two items are not issues today (the open issues are #16, #17 and #26). On approve, each is filed as
below and the section is deleted by this issue's PR.

## 1. gate: the required-sprites half of the theme gate runs in CI

**Problem.** The README says: "Run the theme gate in CI: the contrast part is done (`tests/gate.rs` gates every
`*.json` in `schemes/` against blocks at the `rev` pinned in `Cargo.toml`; `just check` runs it locally); the
required-sprites part is still to do."

**Wanted.** A pack whose `sprites.svg` lacks a sprite its theme needs fails `just check`.

**AC.**
- A fixture pack under `fixtures/packs/` with one required sprite missing fails the test gate, and the failure names
  the sprite.
- The packs in `packs/` pass.

**Notes.** First check what blocks' `check_pack` covers at the pinned `rev`: if it already checks required sprites,
close this with the test that proves it. A new rule belongs in blocks (blocks holds the rules), so it is a blocks
issue first and a pin bump here.

## 2. design: the build scripts write to this repo, and CI rebuilds the packs and compares

**Problem.** The README says: "Point the build scripts in `design/` at this repo's folders (they still write to
herdsman's paths), and have CI rebuild the packs from `design/` and compare."

**Wanted.** Each pack in `packs/` is what its script in `design/` builds, and CI proves it.

**AC.**
- Each `design/<name>/` build script writes into `packs/<name>/` of this repo; no herdsman path is left in `design/`.
- A gate rebuilds every pack and fails on any byte that differs from the committed files.

**Notes.** Queue it `--architect`: the packs become generated files (the generator command goes under `generated`
and `generate` in `.drover/arch.toml`), and the gate needs node on the CI runner. bush is the model:
`design/bush/pack.mjs` builds it and `packs/bush/SHA256SUMS` records the result.
