<p align="center">
  <img src="assets/comic.jpg" width="760" alt="The only valid measurement of AI code quality: WTFs/token">
  <br>
  <sub>After <a href="https://www.osnews.com/story/19266/wtfsm/">Thom Holwerda's 2008 OSNews comic</a>.</sub>
</p>

<h1 align="center">wtf-review</h1>

<p align="center">
  <em>Your agent turned a 30-line fix into a 1,200-line PR. The tests pass. The linter is green. You open the diff and say: <strong>WTF is this?</strong></em>
</p>

---

You give a coding agent a small bug fix. It comes back with 14 changed files, a configurable framework, 47 passing tests, and an approval from your standards reviewer: *"Looks good! Rename `foo` on line 312 and add a null check to the regex Markdown parser."*

Other review skills catch real defects, but they also push PRs toward bloat by polishing code inside a flawed design. `wtf-review` does not replace them. It is the counterweight that runs before them:

1. Run `wtf-review` first to settle the design and cut unnecessary machinery.
2. Write any accepted trade-offs into the ticket or PR so later reviewers do not re-flag them as bugs.
3. Run bug-focused and standards reviewers on the settled design.
4. Re-run `wtf-review` only if fixes make the diff grow.

No smell list. Static and read-only. Just 44 lines: [`skills/wtf-review/SKILL.md`](skills/wtf-review/SKILL.md).

<p align="center">
  <img src="assets/hero.jpg" width="840" alt="wtf-review: Your agent turned a 30-line fix into a 1,200-line PR.">
</p>

---

## In practice

| What the PR did | What checklist reviews said | What `wtf-review` said |
| --- | --- | --- |
| Rendered structured data to Markdown, then wrote a regex parser to read it back into structs | *"Reuse the shared schema type in the parser and validate extra list items."* | *"You already had structured data. Why render it to Markdown just to regex-parse it back?"* |
| Threaded a `production: boolean` flag through config, server boot, and 18 test files to weaken a security check for a QA browser | *"Validate `production` at runtime so it can't be omitted, and rename the flag."* | *"Why does a QA browser workaround set the server's security model? Fix the QA browser flag and delete the branch and second router."* |
| Turned a bounded retry fix into a closure-based server action queue replaying user commands on a timer | Flagged 16 local smells and typing issues across 19 files | Pointed at the single stored closure driving most of the diff and suggested a command-free restore |

---

## Compared with `ponytail-review`

[`ponytail-review`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-review/SKILL.md) is a strong bug-first reviewer. It caught real bugs in these same PRs, including a base36 PID encoder where process ID `17383` spells `"dev"` and fails a safety check.

Because `ponytail-review` reads the diff first and ranks *Bug* #1 and *Lean* #6, it gets pulled into the PR's framing. On bloated diffs, it patches bugs inside bad machinery instead of deleting the machinery. `wtf-review` predicts the smallest solution from the goal before reading the diff, requires naming what the smallest design gives up, and parks bugs in a one-line `Defects` list with no fix design.

The examples below are anonymized from real PRs tested on Claude Opus and OpenAI Codex.

| PR | `ponytail-review` | `wtf-review` |
| --- | --- | --- |
| **Bloated 172-line form-save store** (+541 lines for a 1-line remount key bug) | **Claude Opus:** accepted the store, patched a reverse-order bug inside it, and reported `"Lean: -15 lines possible."`<br>**OpenAI Codex:** 0 lean findings, plus 5 more patches inside the store. | **Claude Opus:** *"A project-wide save-sequencing framework where a remount fix was needed."* Proposed deleting the store back down to ~10 lines.<br>**OpenAI Codex:** *"Remove the second canonical state owner"* and *"Simplify overlapping saves before modeling their permutations."* |
| **Clean 14-line version of that same fix** (+14 production lines) | **OpenAI Codex:** filed 4 `Must fix` items asking for echo tracking, pending-revert logic, lifting state to a parent store, and per-draft error tracking.<br>**Claude Opus:** approved with a `Should fix` expanding the ref to a `Set<string>`. | **OpenAI Codex (3/3 runs):** *"The implementation is proportionate at 14 added production lines."* Asked for zero new tracking state and listed the rare echo race as a one-line `Defects` note. |
| **1,000-line test-database isolation PR** (250-line advisory-lease cleanup + false ticket premise) | **OpenAI Codex:** reported `"Lean: -6 lines possible."` Patched the base36 PID encoder and asked for a schema-isolation fallback.<br>**Claude Opus:** `"Lean: -200 lines possible"` and spread the unexamined scope drift into another verify command instead of questioning the ticket. | **Claude Opus:** *"Stale-database cleanup is far heavier than its risk calls for."* Caught that the ticket's own premise was false in the repo and recommended updating the ticket.<br>**OpenAI Codex:** *"Simplify the stale-database cleanup protocol"* and *"Stop encoding a process registry into database names."* |
| **Justified 8-line row lock** (+68 lines with a concurrency race test) | **Claude Opus:** `"Looks good. Ship."`<br>**OpenAI Codex:** 2 `Must fix` edge-case races outside the change plus a second lock test. | **Claude Opus and OpenAI Codex:** `0 needing action`. Kept both the row lock and the custom race test with explicit reasons. |

Use `wtf-review` first to keep the design small, then let a bug-first reviewer like `ponytail-review` hunt edge cases inside it.

---

## License

Public domain under [The Unlicense](LICENSE). Do whatever you want with it.
