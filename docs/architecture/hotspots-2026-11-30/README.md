# Hotspots week of 2026-11-30: the arch config is shared, with a line limit (#30)

## Summary

Decision: the arch config file is hot because of setup churn, not feature work. Two changes were made there and then undone (the lock on the CI file, the docs check's settings), one moved the gates to gatekeeper, and one was last week's hotspots fix, which by rule adds its lines there. A PR that adds a scheme or a pack has never touched it, and nothing conflicted. So it is not split. It is listed as a shared file with a limit of 100 lines (68 today, 73 after), which takes it off the hot list. Reaching the limit is the signal to split it into one file per topic, as cooee did.
Slices: one PR, five lines in the arch config: the shared entry and its line limit.
Open questions: (1) the line cap was turned off in #16, but its settings file, its lock and its rule line are still in the repo. File that cleanup as its own issue (recommended, draft in the ADR), or fold it into this PR?

Then read [adr.md](adr.md) for the options and the reasons.

## How a PR reads after this

Nothing changes for a PR that edits the file, until the file is full:

| The PR | What it does in `.drover/arch.toml` | After this |
|---|---|---|
| adds a scheme or a pack | nothing | as today |
| converts a hot file (an approved hotspots ADR) | adds the ADR's lines | as today |
| adds a rule: a ban, a size limit | adds one block | as today |
| follows a tool change (a gatekeeper pin that moves a key) | edits what the tool names | as today |
| takes the file past 100 lines | | refused by arch-check, see below |
| edits it while another open PR does | | an ordinary update round, as with any file |

The weekly report stops listing the file: `drover hotspots swag` counts it in its header's "decided files" and leaves
it out of the table.

The refusal at the limit, as `drover arch-check` prints it:

```text
.drover/arch.toml:1: `.drover/arch.toml` is 108 lines, over 100 (baseline None)
```

## The lines

Two edits, both in `.drover/arch.toml`. A new second line, under `frozen`:

```toml
shared = [".drover/arch.toml"]
```

and a second size rule at the end of the file:

```toml
[[size]]
paths = [".drover/arch.toml"]
max_file_lines = 100
```

`shared` means: many PRs touch this file by nature, so it is never on the hot list. The check accepts a shared file
only when a size rule covers it, which is why the two go together. The file is 68 lines today and 73 after: the
limit leaves room for about five more rules (a ban is five lines, a collected folder four).

## Who edits what

| Part of the file | Who adds a line | When |
|---|---|---|
| `frozen`, `[[collect]]`, `generated`, `shared` | the PR of an approved hotspots ADR | the ADR ends with the exact lines |
| `[[ban]]`, `[[size]]`, `[comments]` | a lesson lane, or an issue that asks for the rule | a mistake becomes a check |
| any key a tool renames or moves | the PR that bumps that tool's pin | the tool's error names the edit |
| the 100 in the new size rule | nobody: an ADR replaces it | the file is full |

A scheme, pack, crate or docs PR has no reason to open the file.

## State

The file's own life, not run-time state:

```mermaid
stateDiagram-v2
    [*] --> hot: 5 PRs in 14 days (today)
    hot --> shared: this issue's PR merges
    shared --> shared: a PR adds a rule, 100 lines or fewer
    shared --> full: a PR would pass 100 lines (arch-check exits 1)
    full --> shared: dead lines deleted in that PR
    full --> generated: an ADR splits it, one file per topic, a script writes it
```

`generated` is cooee's layout (option 2 in the ADR). It is named here so the lane that hits the limit knows the
next move is an architect issue, not a bigger number.

## What impl proves

Run in a scratch clone of this branch with the two edits applied, 2026-12-04:

```sh
drover arch-check --base origin/staging   # exit 0, 0 violations
```

and the two failures, each on top of the conversion commit, uncommitted, restored after:

```sh
# the size rule removed: exit 1
#   .drover/arch.toml: shared `.drover/arch.toml` falls under no `[[size]]` rule: a shared file must be kept from growing
# seven five-line bans appended (108 lines): exit 1
#   .drover/arch.toml:1: `.drover/arch.toml` is 108 lines, over 100 (baseline None)
drover arch-check --base HEAD
```

Not run here: the `core/arch` gate at the pinned gatekeeper 1.7.0 (the lane hook refuses a local gate run). Its
source at that tag carries the same two rules; CI is the run. After the merge, `drover hotspots swag` no longer
lists the file.
