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

**Before you tune the retry queue, ask why a failed save needs a queue at all.**

`wtf-review` reads the goal first and predicts how small and boring the fix should be. Then it opens the diff. If the implementation adds a queue, the review treats the whole queue as one decision. What does it cost to keep? What would users lose if you deleted it?

The [45-line skill](skills/wtf-review/SKILL.md) is static and read-only. It can flag an obvious bug along the way. It leaves the bug hunt to your usual reviewers.

<p align="center">
  <img src="assets/hero.jpg" width="840" alt="wtf-review: Your agent turned a 30-line fix into a 1,200-line PR.">
</p>

---

## In practice

| What the PR did | What checklist reviews said | What `wtf-review` said |
| --- | --- | --- |
| Stored a document as editable Markdown, then regex-parsed it back into structured UI cards | Reuse the shared schema type inside the parser and check extra list items | Treated an editable Markdown document like a structured database record. Render the Markdown directly or store it structured. |
| Threaded a `production: boolean` flag through config, server boot, and 18 test files to weaken a security check for a QA browser | Validate `production` at runtime so it cannot be omitted, and rename the flag | The extra guard works around a GET with a side effect and a QA browser quirk. Fix the cause and delete the flag and second router. |
| Turned a bounded retry fix into a closure-based server action queue replaying user commands on a timer | Flagged 16 local smells and typing issues across 19 files | Pointed at the single stored closure driving most of the diff and suggested a command-free restore |

---

## How to use it

Give the agent the original issue and the diff. A fresh session helps it form an expectation before it sees the implementation.

> Use `wtf-review` on this PR. Read the linked issue first. What can we simplify, and what would we give up?

1. **Run the design review first.** An `Action` is a simplification you can make within the current goal. A `Keep` explains which behavior the smaller design would lose.
2. **Settle the trade-offs.** A `Reconsider` is a question for whoever owns the requirement. For example, should a failed save replay automatically, or can the editor keep the draft and let the user retry? Record the decision in the PR.
3. **Review the remaining code** for correctness, security and test coverage.

## How often did it catch unnecessary work?

We compared `wtf-review` with `ponytail-review` on 36 public PRs across 24 projects. Two models reviewed each PR twice per skill, so each decision appears four times.

| Design review outcome | `wtf-review` v11 | [`ponytail-review`](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-review/SKILL.md) |
| --- | ---: | ---: |
| Proposed a workable simplification | 27/28 (96%) | 17/28 (61%) |
| Flagged a trade-off for the owner to decide | 18/32 (56%) | 2/32 (6%) |
| Preserved justified complexity | 81/84 (96%) | 83/84 (99%) |

The hardest call was recognizing when a requirement needed a second look. In the first run, a short prompt asking for simpler code caught the same 14/14 clear simplifications as v11. It flagged 2/16 decisions for the owner, compared with 8/16 for v11.

We scored design decisions only. General bug findings earned no points. See [the scoring rules, repeat results and coding experiments](BENCHMARKS.md).

---

## License

Public domain under [The Unlicense](LICENSE). Do whatever you want with it.
