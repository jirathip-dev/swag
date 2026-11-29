# ADR: hotspots week of 2026-11-23: the README becomes a front page, one docs page per area (#26)

## Summary

Decision: the README is hot because it repeats facts that live elsewhere (the pack names, the scheme count, where each folder came from, the gate list, a to-do list), so a PR that changes one of them has to fix the README too. It becomes a short front page that only links. Each area gets its own page in the docs folder (the crate, a new look, the gates, the layout). The repeated facts are deleted, not moved, and the front page is locked so it cannot grow back.
Slices: one PR. 1 the four area pages, 2 the front page cut down to its intro and a table of links, 3 the lock in the arch config.
Open questions: (1) the README's "Still to do" list holds two items that are not issues today. I delete the list and you file them as two issues (drafts in `follow-ups.md`, recommended), or they stay as a page in the docs folder?

Status: proposed (architect lane, 2026-11-29). Read [README.md](README.md) first.

## Question

`README.md` is the one hot file: 5 of the 7 PRs merged in 14 days edited it. No conflict was predicted and no update
round was needed, so nothing has collided yet; the cost so far is that almost every PR carries a README edit. How is
the file laid out so that a PR which adds a pack, a scheme or a gate does not have to touch it?

## Why each PR touched it

| PR | What it did | README lines it changed | The fact's real home |
|---|---|---|---|
| #8 | the bush pack | "bush" added to the pack names in the intro; the scheme count 12 to 14; "Came from" for two folders; one to-do item removed | `packs/`, `schemes/`, `SOURCE`, an issue |
| #10 | gates through gatekeeper | the Gates paragraph, a list of gate names | `.gatekeeper/`, gatekeeper's README |
| #14 | the scheme gate in CI | a to-do item added, half done | an issue |
| #20 | the docs check turned on | two "Came from" cells: the check refused backticked paths of other repos | `SOURCE` |
| #23 | a docs fix | the stale scheme count dropped (26 schemes by then, the README said 14) | `schemes/` |

Four of the five edits keep a copy of a fact in step with its source, and #23 exists only because a copy had gone
stale. "The crate", "Pinning it" and "A new look" have not changed since they were written.

## Options

1. **Front page, one page per area, repeated facts deleted, front page frozen (chosen).** Layout in `README.md` of
   this folder.
2. **Split by section, text unchanged** (what drover did with its four big docs). The same PRs then edit a docs page
   instead of the README: #8 would still edit three places. It moves the heat, and the copies still go stale.
3. **A README inside each data folder** (`schemes/`, `packs/`, `legacy-board/`, `design/`). `tests/gate.rs` takes the
   entries of `schemes/` and `packs/` as the list of schemes and packs, so a README there fails it; herdsman's board
   reads `legacy-board/`; and a docs edit under `schemes/` or `packs/` would start the test gate.
4. **Generate the lists** (pack names, counts) into the README with a command listed under `generated`. A script, a
   CI step and a generated file to keep a list nobody needs: the folder is the list.
5. **Freeze only, or class it `shared`.** Frozen without a split leaves the Gates and Layout text nowhere to grow.
   `shared` is for code under a `[[size]]` rule; a README has none.

## Decision

- `README.md` keeps its intro, without the pack names, and one table of links to the four area pages, then a link to
  the docs folder. It is `frozen`.
- The docs folder (`*.md` directly in it) is the collected folder: one page per area, `crate`, `new-look`, `gates`,
  `layout`. A new area is a new file.
- Deleted, not moved: the pack names, the scheme count, the "Came from" column (that is `SOURCE`, which has the
  exact commits), the names of gatekeeper's own gates, and "Still to do" (two issues, `follow-ups.md`).
- "The crate", "Pinning it" and "A new look" move word for word.

## Consequences

- A PR that adds a pack or a scheme edits no doc. Of the last five README edits, one would remain, in the gates page.
- The lock is checked from the PR's base: the conversion PR may rewrite the README freely, and every PR after it is
  refused a line added to it (`drover arch-check`, in the `core/arch` gate and in `turn done`). An edited line still
  passes, so a pack name could be typed back into the intro; nothing checks that, and the review of a one-line
  README edit is the guard.
- `README.md` leaves the hotspots list when the PR merges: a frozen file is never listed.
- The front page says less: how to pin the crate is one click away.
- #16 and #17 are in flight and both edit `.drover/arch.toml` (they drop `[docs]`), not the README. This PR's two
  edits to that file are in other hunks; whichever merges second gets an ordinary update round at worst.
- The docs check needs no change: it reads `docs/**/*.md` before and after #16 and #17.

## Not in this issue

- `src/lib.rs` lists every scheme and pack by hand, and `tests/gate.rs` names the four packs. Both are central lists,
  neither is on the hot list (the crate has no build script by rule, so a glob cannot collect them). Next week's
  report decides.
- `SOURCE` is one shared file with a line per origin. One PR in 14 days touched it.

## `.drover/arch.toml`

The impl lane makes these two edits in the PR that converts the file. Line 1 becomes:

```toml
frozen = ["ci/cap.toml", "README.md"]
```

and this block goes after the `.gatekeeper/gates` one:

```toml
[[collect]]
dir = "docs"
glob = "*.md"
```
