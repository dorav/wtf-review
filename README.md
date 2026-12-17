<p align="center">
  <img src="assets/logo.jpg" width="220" alt="wtf-review mascot">
</p>

<h1 align="center">wtf-review</h1>

<p align="center">
  <em>Your agent turned a 30-line fix into a 1,200-line PR. The tests pass. The linter is green. You open the diff and say: <strong>WTF is this?</strong></em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skill-42%20lines-ef4444?style=flat-square" alt="42 lines">
  <img src="https://img.shields.io/badge/smell%20list-zero-111111?style=flat-square" alt="Zero smell list">
  <img src="https://img.shields.io/badge/license-Unlicense-111111?style=flat-square" alt="Unlicense">
</p>

<p align="center">
  <img src="assets/hero.jpg" width="880" alt="wtf-review: Your agent turned a 30-line fix into a 1,200-line PR.">
</p>

---

You give a coding agent a small bug fix.

It comes back with 14 changed files, a configurable framework, 47 passing tests, and an approval from your standards reviewer: *"Looks good! Rename `foo` on line 312 and add a null check to the regex Markdown parser."*

I built `wtf-review` because checklist reviewers keep polishing code that should be deleted. It is a 42-line skill that steps back, predicts how boring the fix ought to be before opening the diff, and asks why the extra machinery is there at all.

> **Code quality is measured in WTFs per token.**

<p align="center">
  <img src="assets/comic.jpg" width="680" alt="The only valid measurement of AI code quality: WTFs/token">
  <br>
  <sub>After <a href="https://www.osnews.com/story/19266/wtfsm/">Thom Holwerda's 2008 OSNews comic</a>.</sub>
</p>

---

## Install

### Claude Code plugin marketplace

```bash
/plugin marketplace add dorav/wtf-review
/plugin install wtf-review@wtf-review
```

### skills CLI

Works with Claude Code, Codex, Cursor, Windsurf, and other agents:

```bash
npx skills add dorav/wtf-review
```

### Manual copy

```bash
mkdir -p ~/.agents/skills/wtf-review
curl -fsSL https://raw.githubusercontent.com/dorav/wtf-review/main/skills/wtf-review/SKILL.md \
  -o ~/.agents/skills/wtf-review/SKILL.md
```

For a project-local Claude Code install, copy `SKILL.md` to `.claude/skills/wtf-review/SKILL.md`.

---

## Use it

Ask for it by name or keyword when you want a sanity check on a diff or a set of files:

```text
Use wtf-review to review this PR.
```

```text
Run a WTF review on these 5 files: ...
```

Run `wtf-review` in tandem with your other review skills, not instead of them. Standards, spec, and bug-hunting reviews catch real defects, but they also tend to push PRs toward bloat and over-engineering by asking for more wrappers, guards, and validation inside a flawed design. `wtf-review` acts as the counterweight. It questions the premise and overall shape while your other review skills check contracts, edge cases, and local rules.

---

## Why checklist reviews miss AI slop

Standards checklists and spec reviews judge a diff from inside the author's premise. Once an agent builds the wrong abstraction and writes a thorough PR description defending it, checklist reviewers help tidy up the wrong design.

Three real regressions from our blind eval show the split:

| What the PR did | What Standards + Spec said | What `wtf-review` said |
| --- | --- | --- |
| Rendered structured data to Markdown, then wrote a regex parser to read it back into structs | *"Reuse the shared schema type in the parser and validate extra list items."* | *"You already had structured data. Why render it to Markdown just to regex-parse it back?"* |
| Threaded a `production: boolean` flag through config, server boot, and 18 test files to weaken a security check for a QA browser | *"Validate `production` at runtime so it can't be omitted, and rename the flag."* | *"Why does a QA browser workaround set the server's security model? Fix the QA browser flag and delete the branch and second router."* |
| Turned a bounded retry fix into a closure-based server action queue replaying user commands on a timer | Flagged 16 local smells and typing issues across 19 files | Pointed at the single stored closure driving most of the diff and suggested a command-free restore |

---

## How it works

`wtf-review` has no smell list. Early drafts had one, and models spent their budget hunting for those buckets while missing the bigger design mistake.

Instead, the skill runs four steps:

1. **Predict blind.** Read only the ticket or issue first, before the code or the PR description, and write down how small and boring the fix should be. For an audit, read only module names, exports, and callers first.
2. **Zoom out and log WTFs.** Compare what was built against that prediction. Skip style nits and local polish inside code that should not exist.
3. **Challenge the premise.** Having a reason is not a free pass. Trace each WTF to its root cause and weigh non-code exits: fix it upstream, simplify, change or drop the requirement, or defer. Never excuse a real bug or wrong failure handling as a trade-off.
4. **Score and rank.** Report `N WTFs (M needing action) in L lines read`, worst consequence first. Zero WTFs is a normal outcome on a clean diff.

The whole skill is 42 lines: [`skills/wtf-review/SKILL.md`](skills/wtf-review/SKILL.md).

---

## Blind eval

We tested the skill against a two-axis Standards + Spec review on 5 historical regressions from a TypeScript codebase: 4 PRs and 1 five-file audit. Every one of them had passed earlier reviews.

We ran 28 isolated read-only reviews across two frontier model families on high reasoning, using spoiler-free fixtures and each commit's own standards file. We saved every output verbatim, shuffled and anonymized them, and had two independent graders, one from each model family, score every finding against the actual code.

<p align="center">
  <img src="assets/benchmark.svg" width="880" alt="Blind eval: wtf-review alongside Standards + Spec review">
</p>

Both blind graders ranked `wtf-review` first overall, with a 1.70 mean rank compared to 2.60 to 3.10 for Standards + Spec, and zero false positives across 26 actionable findings on the top model. On the Markdown round-trip and QA security-flag regressions, both Standards + Spec runs only reached partial credit by patching inside the flawed design, while both `wtf-review` runs hit the root cause. On clean control PRs, `wtf-review` returned zero findings needing action where Standards reviews still raised 2 or 3 nits.

### Why run it in tandem

`wtf-review` does not replace standards, spec, or maintainability review skills. It is meant to run alongside them.

Those review skills are good at catching missed spec lines, third-party SDK contract bugs, production config gaps, and edge cases. Left on their own, though, they often encourage over-engineering. In our eval, checklist reviewers repeatedly asked for stricter runtime checks, extra validation, and cleaner types inside abstractions that should have been deleted.

`wtf-review` pulls the other way. It checks whether the code and its premise are worth the complexity, while your other review skills check that the remaining code is sound. In our 5-file vendor audit, the standards reviewer caught all 5 historical incidents while one model running `wtf-review` alone missed vendor config bugs. Running both caught every historical target across all 5 cases.

---

## License

Released into the public domain under [The Unlicense](LICENSE). Do whatever you want with it.
