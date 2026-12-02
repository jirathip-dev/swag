# Hotspots week of 2026-11-23: the README stops repeating the repo (#26)

## Summary

Decision: the README is hot because it repeats facts that live elsewhere (the pack names, the scheme count, where each folder came from, the gate list, a to-do list), so a PR that changes one of them has to fix the README too. It becomes a short front page that only links. Each area gets its own page in the docs folder (the crate, a new look, the gates, the layout). The repeated facts are deleted, not moved, and the front page is locked so it cannot grow back.
Slices: one PR. 1 the four area pages, 2 the front page cut down to its intro and a table of links, 3 the lock in the arch config.
Open questions: (1) the README's "Still to do" list holds two items that are not issues today. I delete the list and you file them as two issues (drafts in `follow-ups.md`, recommended), or they stay as a page in the docs folder?

Then read [adr.md](adr.md) for the options and the reasons. [follow-ups.md](follow-ups.md) holds the two issue drafts.

## How a PR reads after this

What a lane touches for each kind of change, next to what the last 14 days' PRs touched:

| The PR | Docs it edits after | Docs it edited before |
|---|---|---|
| adds a pack | none: the folder under `packs/` is the list | README intro (the names in brackets), Layout (#8) |
| adds or renames schemes | none: `schemes/` is the list | README Layout, the count (#8, then #23 to drop it) |
| brings files in from another repo | `SOURCE`, as today | README Layout, "Came from" (#8, #20) |
| changes swag's own gate or the gatekeeper config | the gates page | README Gates (#10) |
| finishes or finds work | none: it closes or opens an issue | README Still to do (#8, #14) |
| changes what the crate hands out | the crate page | README The crate |
| adds a top-level folder | one row in the layout page | README Layout |
| adds a section to the README | refused by arch-check, which names the docs folder | allowed |

Replayed on the five PRs that made the file hot (#8, #10, #14, #20, #23): none touches `README.md`, one (#10)
touches the gates page.

## The files

```text
README.md            the front page: the intro and one table of links. Frozen.
docs/crate.md        "The crate" and "Pinning it", text unchanged
docs/new-look.md     "A new look", text unchanged
docs/gates.md        "Gates", cut to what swag owns
docs/layout.md       "Layout", without the "Came from" column
```

The front page, whole:

```markdown
# swag

The theme package for blocks apps: every colour scheme and every theme pack lives here and nowhere else. blocks
holds the rules (the scheme type, the contrast gate, the pack check); swag holds the looks. A swag is the bundle a
drover carries.

| To | Read |
|---|---|
| use the crate in an app, or pin it | [docs/crate.md](docs/crate.md) |
| add or change a scheme or a pack | [docs/new-look.md](docs/new-look.md) |
| see what CI checks | [docs/gates.md](docs/gates.md) |
| find a folder | [docs/layout.md](docs/layout.md) |

Every page, one per area: [docs/](docs/).
```

What each page says, and what it leaves out:

| Page | Holds | Leaves out, and where that fact lives |
|---|---|---|
| front page | what swag is, the links | the pack names (the folders under `packs/`) |
| crate | the two functions, what a pack's files are, the pin snippet | nothing |
| new look | design first, then the files land | nothing |
| gates | gates run through gatekeeper at the pin in `.gatekeeper/config.toml`; `just check` is CI's command; what `.gatekeeper/gates/test.toml` checks; the rules are in `.drover/rules.md` | the names of the gates gatekeeper's packs own (gatekeeper's README, they change with its version) |
| layout | one row per top-level folder: what it holds | the scheme count (`schemes/`), where each folder came from (`SOURCE`) |

"Still to do" has no page: its two items become issues (open question 1).

## Who edits what

- `README.md` links to the area pages and names nothing else in the repo. `frozen` in `.drover/arch.toml` fails a
  PR that adds a line to it; an edited or removed line passes.
- An area page belongs to the paths it describes. A PR edits a page only when it changes those paths:

  | Page | Its paths |
  |---|---|
  | crate | `src/`, `Cargo.toml` |
  | new look | the design-first rule in `.drover/rules.md` |
  | gates | `.gatekeeper/`, `.github/workflows/` |
  | layout | a top-level folder added, removed or renamed |

- A page states no fact that a folder listing, `SOURCE`, a config file or an issue already states. It may name the
  folder or the file.
- A new area is a new file in the docs folder and nothing else. The front page's table is closed at today's four
  pages; its last line links the folder, which lists every page.
- `docs/design/` and `docs/architecture/` are records and do not change here.
- No page goes inside `schemes/`, `packs/` or `legacy-board/`: `tests/gate.rs` reads those folders' entries as the
  list of schemes and packs, and herdsman's board reads the third.

The existing docs check already reads every page in the docs folder (today `[docs]` in `.drover/arch.toml`, after
#16 and #17 gatekeeper's own docs gate), and its `watch` on `.gatekeeper/config.toml` is answered by a line in the
gates page. No check config changes.

## State

None: these are static files. No statechart.

## What impl proves

```sh
drover arch-check --base origin/staging     # exit 0: the conversion itself passes, the lock is read from the base
just check                                  # exit 0
printf '\n## New\n' >> README.md            # on top of the conversion commit, uncommitted
drover arch-check --base HEAD               # exit 1: README.md:N: `## New` added to a frozen list: add one file per entry in ... `docs/*.md` instead
git checkout README.md
```
