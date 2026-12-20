<p align="center">
  <img src="assets/comic.jpg" width="760" alt="The only valid measurement of AI code quality: WTFs/token">
  <br>
  <sub>After <a href="https://www.osnews.com/story/19266/wtfsm/">Thom Holwerda's 2008 OSNews comic</a>.</sub>
</p>

<h1 align="center">wtf-review</h1>

<p align="center">
  <em>Your agent turned a 30-line fix into a 1,200-line PR. The tests pass. The linter is green. You open the diff. <strong>WTF is this?</strong></em>
</p>

---

Say the ticket is "Don't lose my draft when a save fails." Your agent builds a retry queue. The code reviewer wants to know how many times it should retry.

I'd ask a different question. We just told the user the save failed. Should we keep trying behind their back?

[`wtf-review`](skills/wtf-review/SKILL.md) reads the ticket and sketches the smallest fix it expects before opening the diff. In this case, the editor could just keep the draft. That saves us a queue and costs the user another click on Save.

<p align="center">
  <img src="assets/hero.jpg" width="840" alt="wtf-review: Your agent turned a 30-line fix into a 1,200-line PR.">
</p>

---

## How to use it

Start a fresh session so the agent hasn't seen the implementation. Give it the PR and the original issue.

> Use `wtf-review` on this PR. Read the linked issue first. What can we simplify, and what would we give up?

Run it before your usual code review. The skill is 45 lines long. It flags obvious bugs as it reads, but never edits files or runs tests.

## How to read the review

The agent labels each design decision it calls out. Take the retry queue above. Which label it gets depends on what the ticket promises.

- `Action` means there's a simpler fix. If the ticket says users retry manually, drop the queue and keep the draft in the editor.
- `Reconsider` means the ticket leaves a choice open. "Don't lose my draft" says nothing about retries. Ask whoever owns the requirement whether the app should save on its own after telling the user it failed. Record the answer in the PR.
- `Keep` means the simpler fix would break a promise. If offline edits must sync when the connection returns, a draft that waits for another click on Save won't do.

Once you've settled the design, review the remaining code for bugs, security issues and test coverage.

## What reviewers caught on real PRs

| What the PR did | Checklist reviews | `wtf-review` |
| --- | --- | --- |
| Let users edit Markdown, then parsed it back into UI cards with a regex | Reuse the shared schema type and check for extra list items. | Why parse the document back into cards? Render the Markdown directly, or store the cards as structured data. |
| Passed a `production` flag through server config, startup code and 18 test files to relax a security check for a QA browser | Rename the flag and check at runtime that callers supplied it. | The QA browser triggered a GET request with a side effect. Fix the GET and delete the flag and the second router. |
| Queued user commands for replay on a timer to handle retries | Flagged 16 issues with types and code structure across 19 files. | One stored closure accounted for most of the diff. Restore the state without replaying the command. |

## How often did it catch unnecessary work?

We compared `wtf-review` and `ponytail-review` on 36 public PRs across 24 projects. Two models reviewed each PR twice per skill, so the 28 attempts in the first row cover seven decisions. We scored design decisions only. Bugs didn't count.

| Design review outcome | `wtf-review` v11 | [`ponytail-review`](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-review/SKILL.md) |
| --- | ---: | ---: |
| Proposed a workable simplification | 27/28 (96%) | 17/28 (61%) |
| Flagged a trade-off for the owner to decide | 18/32 (56%) | 2/32 (6%) |
| Preserved justified complexity | 81/84 (96%) | 83/84 (99%) |

In the first run, a short prompt asking for simpler code did just as well as v11 on the obvious cuts. Both scored 14/14.

Questions like "Should we retry that save?" were harder. The short prompt earned full credit on 2 of 16 attempts. v11 got 8 of 16.

[How we scored the reviews and what the coding agents changed](BENCHMARKS.md)

---

## License

Public domain under [The Unlicense](LICENSE). Do whatever you want with it.
