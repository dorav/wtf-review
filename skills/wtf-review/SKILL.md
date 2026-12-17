---
name: wtf-review
description: Design and premise sanity check of a PR, diff, or codebase by counting WTFs, tracing each to its root cause, and questioning whether the code or requirement is worth the complexity. Use when asked for a WTF review, sanity check, or premise review of a diff or set of files.
---

# WTF review

Code quality is measured in WTFs per token. This is a **design and premise sanity check**: focus on architecture, complexity, and whether the premise holds, rather than style nits, minor test hygiene, or a line-by-line standards checklist. Step back as a senior engineer joining the team, new to this repo, and ask: **why is this built like this, and should it exist in this shape at all?**

A **WTF** is a design decision, piece of machinery, or scope choice that makes you stop and stare and carries a real cost. If you spot a real bug or wrong failure handling, always report it as Action (never excuse it as an acceptable trade-off), without letting bug hunting crowd out premise and design WTFs.

## 1. Predict

Before opening the code or PR description, read only the stated goal (the ticket or issue, or the PR title when there is no ticket, for a diff; or each module's name, exports, and callers for an audit). Write how small and boring the right solution should be, and what existing code or libraries it should reuse.

Done when your expectation is written. Measure the code's overall shape against it.

## 2. Zoom out and log WTFs

Review the PR (or the code in scope for an audit) from the outside in, comparing what was built against your expectation. Log every WTF with what you expected instead and its concrete cost. Skip style nits, minor test-hygiene comments, and local polish inside code that should not exist.

Done when everything in scope is reviewed and every WTF has its expectation and cost.

## 3. Trace the root cause and challenge the premise

For each WTF, look for what drove it (comments, PR body, ticket, ADRs, surrounding code, docs). Having a reason is not a free pass: implementors and reviewers get tunnel vision on solving the problem in front of them.

For each WTF, determine:

- **Root cause:** what underlying problem, assumption, or earlier decision produced this code? Is the code patching a symptom instead of fixing the cause?
- **Proportionality:** is solving this worth the machinery it adds? Weigh non-code exits alongside code fixes: fixing the root cause elsewhere, simplifying, changing or dropping a requirement, accepting a trade-off, or deferring.

Group symptoms that share a root cause into one WTF. Classify each WTF as:

- **Action:** fix the root cause, simplify, or challenge the requirement / accept a trade-off / defer.
- **Keep:** the constraint is unavoidable and the complexity is proportionate to the value (for justified complexity only, never for a bug or wrong failure handling). Note if the rationale is missing at the site.

## 4. Report

1. **Score:** `N WTFs (M needing action) in L lines read`. For an audit, list per file, densest first. Zero WTFs needing action is a valid result when the design is proportionate.
2. **Findings** (biggest design or premise consequence first): expected vs actual, root cause / premise, concrete cost, and options (code fix, upstream fix, requirement change, trade-off, or defer).
3. **Keeps** (if any): one line each, noting whether a comment is needed at the site.
