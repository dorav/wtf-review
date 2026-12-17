<p align="center">
  <img src="assets/logo.jpg" width="200" alt="wtf-review mascot">
</p>

<h1 align="center">wtf-review</h1>

<p align="center">
  <em>Your agent turned a 30-line fix into a 1,200-line PR. The tests pass. The linter is green. You open the diff and say: <strong>WTF is this?</strong></em>
</p>

<p align="center">
  <img src="assets/hero.jpg" width="840" alt="wtf-review: Your agent turned a 30-line fix into a 1,200-line PR.">
</p>

---

You give a coding agent a small bug fix. It comes back with 14 changed files, a configurable framework, 47 passing tests, and an approval from your standards reviewer: *"Looks good! Rename `foo` on line 312 and add a null check to the regex Markdown parser."*

Other review skills catch real defects, but they also tend to push PRs toward bloat and over-engineering by polishing code inside a flawed design. `wtf-review` does not replace them. Run it in tandem as the counterweight: it reads only the ticket first, predicts how small and boring the fix should be, and then asks why the extra machinery exists at all.

No smell list. Just 42 lines: [`skills/wtf-review/SKILL.md`](skills/wtf-review/SKILL.md).

<p align="center">
  <img src="assets/comic.jpg" width="660" alt="The only valid measurement of AI code quality: WTFs/token">
  <br>
  <sub>After <a href="https://www.osnews.com/story/19266/wtfsm/">Thom Holwerda's 2008 OSNews comic</a>.</sub>
</p>

---

## In practice

| What the PR did | What checklist reviews said | What `wtf-review` said |
| --- | --- | --- |
| Rendered structured data to Markdown, then wrote a regex parser to read it back into structs | *"Reuse the shared schema type in the parser and validate extra list items."* | *"You already had structured data. Why render it to Markdown just to regex-parse it back?"* |
| Threaded a `production: boolean` flag through config, server boot, and 18 test files to weaken a security check for a QA browser | *"Validate `production` at runtime so it can't be omitted, and rename the flag."* | *"Why does a QA browser workaround set the server's security model? Fix the QA browser flag and delete the branch and second router."* |
| Turned a bounded retry fix into a closure-based server action queue replaying user commands on a timer | Flagged 16 local smells and typing issues across 19 files | Pointed at the single stored closure driving most of the diff and suggested a command-free restore |

---

## License

Public domain under [The Unlicense](LICENSE). Do whatever you want with it.
