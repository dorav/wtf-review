<p align="center">
  <img src="assets/logo.jpg" width="220" alt="wtf-review mascot">
</p>

<h1 align="center">wtf-review</h1>

<p align="center">
  <em>Your agent turned a 30-line fix into a 1,200-line PR. Every test passes. The linter is green. You open the diff and say: <strong>WTF is this?</strong></em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skill-43%20lines-ef4444?style=flat-square" alt="43 lines">
  <img src="https://img.shields.io/badge/smell%20list-zero-111111?style=flat-square" alt="Zero smell list">
  <img src="https://img.shields.io/badge/license-Unlicense-111111?style=flat-square" alt="Unlicense">
</p>

<p align="center">
  <img src="assets/hero.jpg" width="880" alt="wtf-review: Your agent turned a 30-line fix into a 1,200-line PR. 43 lines, zero smell list, predict blind.">
</p>

---

You gave your coding agent a small bug fix.

It came back with 14 changed files, a brand-new configurable framework, 47 passing tests, and a glowing review from your AI standards checker: *"Looks solid! Just rename `foo` on line 312 and add a null check to your regex Markdown parser."*

Nobody stopped to ask the only question that matters: **why does any of this exist?**

**`wtf-review`** is a 43-line agent skill that catches AI slop, ballooned PRs, and galaxy-brained workarounds before you waste an hour polishing code that shouldn't exist.

> **Code quality is measured in WTFs per minute.**

<p align="center">
  <img src="assets/comic.jpg" width="760" alt="WTFs per minute (AI Edition): Boring PR (24 lines) vs AI Slop PR (1,482 lines, 100% coverage)">
  <br>
  <sub>Inspired by <a href="https://www.osnews.com/story/19266/wtfsm/">Thom Holwerda's 2008 OSNews comic</a>.</sub>
</p>

---

## Install

### Claude Code (Plugin Marketplace)

```bash
/plugin marketplace add dorav/wtf-review
/plugin install wtf-review@wtf-review
```

### Universal (`skills` CLI: Claude Code, Codex, Cursor, Windsurf, and more)

```bash
npx skills add dorav/wtf-review
```

### Manual (copy one 43-line file)

```bash
mkdir -p ~/.agents/skills/wtf-review
curl -fsSL https://raw.githubusercontent.com/dorav/wtf-review/main/skills/wtf-review/SKILL.md \
  -o ~/.agents/skills/wtf-review/SKILL.md
```

*(For Claude Code project-local installs, drop `SKILL.md` into `.claude/skills/wtf-review/SKILL.md`.)*

---

## Use it

`wtf-review` sets `disable-model-invocation: true`, so it never fires uninvited or bloats your context. Call it when you want a sanity check:

```text
Use wtf-review to review this PR.
```

```text
Use wtf-review to audit these 5 files: ...
```

That's the whole prompt. No ceremony, no extra instructions required.

**Run it alongside your other review skills.** `wtf-review` is designed to pair with thorough standards, spec, and maintainability reviews such as [Matt Pocock's `code-review`](https://github.com/mattpocock/skills) (Standards + Spec) and [`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins). Run `wtf-review` to sanity-check whether the PR's premise and shape make sense at all, and run your standards/spec/thermo reviews to catch contract violations, edge-case bugs, and implementation debt.

---

## Why normal AI reviews miss AI slop

Standard review prompts (style guides, lint rules, spec checklists, 30-item smell lists) evaluate the diff **inside the author's own premise**. Once an agent builds a bad abstraction and writes a convincing PR description defending it, checklist reviewers happily help polish the mistake.

Three real regressions from our blind benchmark show the gap:

| What the PR actually did | What **Standards + Spec** said | What **`wtf-review`** said |
| --- | --- | --- |
| Rendered structured data to Markdown, then wrote a bespoke regex parser to parse it back into structs | *"Reuse the shared schema type in your parser and validate extra list items."* | *"You already had structured data. Why are you rendering it to Markdown just to regex-parse it back?"* |
| Threaded a `production: boolean` flag across config, server boot, and 18 test files to weaken a security check for a QA browser | *"Validate `production` at runtime so it can't be omitted, and rename the boolean."* | *"Why is a QA browser flag dictating the server's security model? Fix the QA browser config and delete the branch, the flag, and the second router."* |
| Turned a bounded retry fix into a closure-based server action queue replaying user commands behind a timer | Flagged 16 local smells and typing nits across 19 files | Pointed directly at the single stored closure driving 80% of the diff and proposed a command-free restore |

---

## How 43 lines beat a 30-smell checklist

`wtf-review` has **zero smell list**. We tried smell lists during development; they biased models into hunting for those buckets and ignoring bigger premise mistakes.

Instead, the skill forces four simple moves:

1. **Predict blind.** Before opening the diff *or the PR description*, read only the ticket/goal (or module signatures for an audit) and write down how small and boring the right solution should be. The PR description is where tunnel vision lives; you don't let it frame you first.
2. **Zoom out and log WTFs.** Measure the real shape against your expectation. Skip style nits and local polish inside code that shouldn't exist.
3. **Challenge the premise.** *"Having a reason is not a free pass."* Trace each WTF to its root cause and weigh non-code exits (fix it upstream, simplify, drop or change the requirement, defer). Never excuse a real bug or broken failure handling as an "acceptable trade-off."
4. **Score and rank.** Output `N WTFs (M needing action) in L lines read`, worst design consequence first. Zero WTFs is a valid result when a diff is actually clean.

Read the entire skill in 30 seconds: [`skills/wtf-review/SKILL.md`](skills/wtf-review/SKILL.md).

---

## Blind benchmark

We tested the frozen skill against a full two-axis **Standards + Spec** code review on 5 real historical regressions from a production TypeScript codebase (4 PRs + 1 five-file audit; every one of them had passed prior automated and AI reviews).

- **Setup:** 28 isolated read-only runs across two frontier model families (high reasoning). Each fixture used spoiler-free history with the commit's own standards file (zero hindsight leakage).
- **Grading:** All raw outputs were saved verbatim, shuffled, anonymized, and graded blind against the actual code by **two independent graders** (one from each model family).

<p align="center">
  <img src="assets/benchmark.svg" width="880" alt="Blind benchmark results: wtf-review ranked #1 overall by both blind graders and catches premise defects that Standards + Spec misses.">
</p>

### What the data actually showed

- **Ranked #1 overall by both blind graders** (mean rank **1.70** vs **2.60–3.10** for Standards + Spec), with **0 false positives** across 26 actionable findings on the top-performing model.
- **Caught the premise mistakes that checklist reviews only patched:** on the Markdown round-trip and QA security-flag regressions, both Standards + Spec runs only reached partial credit (suggesting fixes inside the flawed design), while both `wtf-review` runs hit the root cause directly.
- **Zero-noise sanity check on clean diffs:** on clean control PRs, `wtf-review` returned `0 needing action` where Standards reviews still generated 2–3 nit findings.

### Run it alongside other review skills (what it does NOT replace)

`wtf-review` is **meant to be run alongside** other review skills, not replace them:

- **Where `wtf-review` wins:** premise mistakes, ballooned PRs, bad abstractions, workarounds patching symptoms, and fast standalone sanity checks.
- **Where [Matt Pocock's `code-review`](https://github.com/mattpocock/skills) and [`thermo-nuclear-code-quality-review`](https://github.com/cursor/plugins) still win:** verifying exact third-party SDK contracts against vendor docs, production config rules, spec line-by-line fidelity, structural refactoring ("code judo"), and exhaustive edge-case checks. In our 5-file vendor integration audit, the standards reviewer with vendor-doc rules caught 5/5 historical incidents, while one model running `wtf-review` alone missed vendor-specific config bugs.

**Best workflow:** pair `wtf-review` (should this exist in this shape at all?) with `code-review` / `thermo-nuclear-code-quality-review` (are the contracts, invariants, and abstractions airtight?). In our blind benchmark, running both caught **100% of historical targets across every case**.

---

## License

Released into the public domain under [The Unlicense](LICENSE). Do literally whatever you want with it.
