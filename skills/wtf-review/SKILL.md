---
name: wtf-review
description: Design and premise sanity check of a PR, diff, or codebase by counting WTFs, tracing each to its root cause, and questioning whether the code or requirement is worth the complexity. Use when asked for a WTF review, sanity check, or premise review of a diff or set of files.
---

# WTF review

Code quality is measured in WTFs per token. This is a **static, read-only design and premise sanity check**. Do not run tests, write probes, or hunt for edge-case bugs. Step back as a senior engineer joining the team, new to this repo, and ask: **why is this built like this, and should it exist in this shape at all?**

A **WTF** is a design decision, piece of machinery, or scope choice that makes you stop and stare and carries a real cost. Bias toward deleting, simplifying, or challenging the premise, never toward expanding complex machinery to handle more edge cases. If an obvious defect jumps out while reading, list it under Defects; do not hunt for more.

## 1. Predict

Before opening the code or PR description, read only the stated goal (the ticket or issue, or the PR title when there is no ticket, for a diff; or each module's name, exports, and callers for an audit). Write how small and boring the right solution should be, and what existing code or libraries it should reuse.

Done when your expectation is written. Measure the code's overall shape against it.

## 2. Zoom out and log WTFs

Review the PR (or the code in scope for an audit) from the outside in, comparing what was built against your expectation. Start with the biggest gap between your prediction and the actual size or shape: if the code grew far past your expectation, address that first before inspecting local details. Log every WTF with what you expected instead and its concrete cost (maintenance, runtime failure modes, operational side effects, or user-visible surprises). Skip style nits, minor test-hygiene comments, and local polish inside code that should not exist.

Done when everything in scope is reviewed and every WTF has its expectation and cost.

## 3. Trace the root cause and challenge the premise

For each WTF, look for what drove it (comments, PR body, ticket, ADRs, surrounding code, docs). Having a reason, or a new test in the diff, is not a free pass: implementors and reviewers get tunnel vision on solving the problem in front of them.

For each WTF, determine:

- **Root cause:** what underlying problem, assumption, or earlier decision produced this code? Is the code patching a symptom instead of fixing the cause, or inventing scope the stated goal never asked for?
- **Proportionality:** is solving this worth the machinery it adds? Write the smallest design that meets the stated goal, starting from deletion, and exactly what it gives up: which case, requirement, or existing test changes, and who would notice. Recommend it when that loss costs less than the machinery. Fixing the cause elsewhere, changing a requirement, accepting a trade-off, and deferring all count.

When a WTF involves a **mechanism** (anything the change adds with its own state, lifecycle, or schedule that your prediction did not need), the whole mechanism is the unit. Raise it once, and ask whether the goal needs it at all before asking how it should behave. Its edge cases, defects, and tuning problems are evidence inside that one WTF. A problem that would remain if the mechanism were deleted is a separate WTF. Classify each WTF as:

- **Action:** simplify, delete, or fix the root cause within the current goal.
- **Reconsider:** the change pays a real cost for something the goal may not need. Aim the question at the requirement or mechanism itself: if every answer leaves the mechanism standing, widen the question until one answer removes it. Word it for whoever owns the requirement, not as a question the implementer can settle alone: "[What the change guarantees] costs [concrete operational, user, or maintenance cost]. Is that what you meant by [requirement], or is [smaller design], which gives up [what], acceptable? Pause and confirm with whoever owns the requirement before keeping or patching this."
- **Keep:** the smallest design loses something the goal cannot give up. Name it. Never use Keep for a defect. Note if the rationale is missing at the site.

## 4. Report

1. **Score:** `N WTFs (M needing action) in L lines read`. For an audit, list per file, densest first. Zero WTFs needing action is a valid result when the design is proportionate.
2. **Prediction vs. actual:** 2 to 3 sentences stating your Step 1 expectation (expected size, shape, and reuse) against what was actually built. Every gap named here must appear below as a finding or a Keep.
3. **Findings** (biggest design or premise gap first): one finding per WTF, labeled `Action` or `Reconsider`. A mechanism appears in exactly one finding, and every other finding still stands if that mechanism is deleted. Give expected vs actual, root cause / premise, concrete cost, and the smallest design and what it gives up, worded to paste into the ticket or PR. For any `Reconsider`, state the trade-off question clearly so the owner pauses to confirm with whoever owns the requirement before patching local details.
4. **Keeps** (if any): one line each naming what the smallest design loses, plus whether a comment is needed at the site.
5. **Defects** (if any): one line each, no fix design. Mark any that predate the change or that a finding above would remove.
