# ADR: hotspots week of 2026-11-30: the arch config is shared, with a line limit (#30)

## Summary

Decision: the arch config file is hot because of setup churn, not feature work. Two changes were made there and then undone (the lock on the CI file, the docs check's settings), one moved the gates to gatekeeper, and one was last week's hotspots fix, which by rule adds its lines there. A PR that adds a scheme or a pack has never touched it, and nothing conflicted. So it is not split. It is listed as a shared file with a limit of 100 lines (68 today, 73 after), which takes it off the hot list. Reaching the limit is the signal to split it into one file per topic, as cooee did.
Slices: one PR, five lines in the arch config: the shared entry and its line limit.
Open questions: (1) the line cap was turned off in #16, but its settings file, its lock and its rule line are still in the repo. File that cleanup as its own issue (recommended, draft in the ADR), or fold it into this PR?

Status: proposed (architect lane, 2026-12-04). Read [README.md](README.md) first.

## Question

`.drover/arch.toml` is the one hot file: 5 of the 7 counted PRs merged in 14 days edited it (today's run). No conflict was
predicted and no update round was needed. It is the file every hot-file conversion must edit, and the tools read it
at one fixed path. How does it leave the hot list without a layout the tools cannot read?

## Why each PR touched it

| PR | Merged | What it changed in the file | Kind |
|---|---|---|---|
| #10 | Nov 21 | froze the CI workflow, collected `.gatekeeper/gates`, dropped an `except` for a deleted folder | the move to gatekeeper |
| #20 | Nov 29 | added `[docs]` | a check turned on |
| #25 | Nov 29 | unfroze the CI workflow | undoes #10's freeze: #16 needed to add lines there |
| #27 | Nov 29 | froze the README, collected the docs folder | last week's hotspots conversion |
| #18 | Dec 2 | removed `[docs]` | undoes #20: gatekeeper 1.7.0 reads it from its own config |

- Four of the five are two do-and-undo pairs. The fifth is the hotspots process itself: every conversion ADR ends
  with lines for this file.
- The PRs that added data did not touch it: the 17 schemes (#13), the scheme gate (#14), the bush pack (#8).
- All five edits are in different hunks, except #25 and #27, which both changed line 1 and merged one after the
  other on the same day without an update round.
- The bar is "5 PRs" however few merge: in a repo with 7 PRs in two weeks, a file is hot only when most PRs touch
  it, and that was the repo's first two weeks of tooling.
- #10 leaves the 14-day window on Dec 5. With no new edit the count is then 4 and the file is off the list by itself.

## Options

1. **Shared, with a line limit (chosen).** `shared` is the arch config's own class for a file many PRs touch by
   nature; the check demands a size rule over it. shed lists its arch config this way. Five lines, no new file.
2. **Generated from a folder** (cooee's way): the rules move to one file per topic in a folder, a script joins them
   and the result is listed `generated`. cooee had 16 PRs on the file, every feature slice added a layer or a ban.
   swag's features add none. It would bring swag's first script, and a command every arch check runs, to keep apart
   edits that have not collided. It is the next step when the limit is reached.
3. **A folder the tools read.** Neither tool has one: gatekeeper and drover each read the one path and refuse an
   unknown key. It needs a change in both and a pin bump here, for a 68-line file.
4. **Freeze it.** A frozen file takes no new line, and every conversion must add lines here. There is no collected
   folder to send them to (that is option 3).
5. **No change.** It leaves the list on Dec 5 (above). It comes back with the next five structure PRs in two weeks,
   and each return costs an architect run and an owner read to reach this same answer. A PR from this issue that
   edits the file without marking it would itself be the fifth.

## Decision

- `.drover/arch.toml` lists itself `shared`, with a `[[size]]` rule of 100 lines over it.
- Nothing else moves. No line is reordered or reformatted.
- At the limit the order is: delete dead lines first; if none, an architect issue splits the file (option 2). The
  limit is not raised by a lane.

## Consequences

- The file leaves the hot list when the PR merges and does not return: a shared file is never listed.
- Two open PRs that both edit it can still conflict, and the second gets an update round. That has not happened
  once, and the weekly hotspots issue yields one conversion PR at a time.
- The limit sits in the file it limits: a PR could raise the 100 in the same diff. Nothing checks that; the review
  of that one-line edit is the guard, as with an edited line in the frozen README.
- A hotspots ADR may still end with lines for this file. About five more rules fit.
- No rule line is added to `.drover/rules.md`: its "don't break .drover/arch.toml's size limits or frozen files"
  already covers the new limit, enforced by `core/arch`.

## Not in this issue

- **The line cap's leftovers (open question 1).** `core/cap` is off since #18 (`.gatekeeper/config.toml`, `[off]`)
  and drover no longer has the command `ci/cap.toml` names. Still here: `ci/cap.toml`, its `frozen` entry, the
  `[[collect]]` block for a `ci/cap.d` folder that does not exist, the line-cap line in `.drover/rules.md` (its
  enforcer is the gate that is off) and the "the line cap" row in `docs/layout.md`. A lane may not edit
  `ci/cap.toml` (the lane hook), so the removal needs the owner's word. Draft issue: "cap: remove the line cap's
  leftovers. AC: the five items above are gone; `ci/` keeps its ratchet folders and the layout row says so;
  `just check` exits 0." It gives this file four lines back.
- **The hot list counts the arch config in every repo.** shed, cooee and now swag each spent an architect run on
  it. Whether `drover hotspots` should treat the file as decided from the start is a drover question.

## `.drover/arch.toml`

The impl lane makes these two edits in one PR. A new line 2, under `frozen`:

```toml
shared = [".drover/arch.toml"]
```

and this block at the end of the file, after the existing `[[size]]` rule:

```toml
[[size]]
paths = [".drover/arch.toml"]
max_file_lines = 100
```
