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

Other review skills catch real defects, but in practice they often push PRs toward bloat by polishing code inside a flawed design. `wtf-review` does not replace them. Use it alongside them as the counterweight. It reads only the stated goal first, predicts how small and boring the fix should be, and asks why the extra machinery exists at all.

No smell list. Static and read-only. Just 44 lines: [`skills/wtf-review/SKILL.md`](skills/wtf-review/SKILL.md).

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

## Compared with `ponytail-review`

[`ponytail-review`](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-review/SKILL.md) also aims for lean code and catches real bugs. In our experience, because it reads the diff first and puts *Lean* last on a six-item checklist, it patched bugs inside bloated designs instead of deleting them. `wtf-review` predicts the smallest fix from the ticket before opening the diff, asks what a simpler design gives up, and parks bugs in a one-line `Defects` list with no fix design.

Tested on the same anonymized PRs with **Opus 5.5 (high)** and **GPT-6.3 Astra (high)**:

| PR | `ponytail-review` | `wtf-review` |
| --- | --- | --- |
| **541-line form-save store** (for a 1-line key bug) | **Opus 5.5:** patched inside the store (`"Lean: -15 lines possible."`)<br>**GPT-6.3 Astra:** 0 lean findings, 5 more patches inside the store | **Opus 5.5:** *"A project-wide save-sequencing framework where a remount fix was needed."* Delete the store.<br>**GPT-6.3 Astra:** *"Remove the second canonical state owner."* |
| **14-line version of that fix** | **Opus 5.5:** ship, plus 1 suggestion to widen tracking<br>**GPT-6.3 Astra:** 4 `Must fix` items prescribing an external store | **Opus 5.5:** simplify echo matching to a per-field check<br>**GPT-6.3 Astra (3/3):** *"The implementation is proportionate at 14 added production lines."* |
| **1,000-line test-DB isolation PR** | **Opus 5.5:** `"Lean: -200 lines possible"`, spread scope drift further<br>**GPT-6.3 Astra:** `"Lean: -6 lines possible."` Asked for a fallback. | **Opus 5.5:** *"Stale-database cleanup is far heavier than its risk calls for."* Caught false ticket premise.<br>**GPT-6.3 Astra:** *"Simplify the stale-database cleanup protocol."* |
| **8-line DB row lock** (control) | **Opus 5.5:** `"Looks good. Ship."`<br>**GPT-6.3 Astra:** 2 `Must fix` races outside the change | **Opus 5.5:** `0 needing action` (kept lock and test)<br>**GPT-6.3 Astra:** `0 needing action` (kept lock and test) |

---

## License

Public domain under [The Unlicense](LICENSE). Do whatever you want with it.
