# Can a review prevent unnecessary work?

We tested whether a reviewer could identify a specific cost, propose a smaller design and explain what someone would lose. We also checked whether it would leave a necessary safeguard alone. Finding unrelated bugs, writing more comments or promising to delete more lines earned no credit.

## Public PR comparison

We selected 40 public PRs across 24 projects outside the earlier benchmark. Two model readers independently assessed each ticket and diff. A third reader checked the decisions before the review results were scored. We kept 36 PRs with support from at least two readers for the same decision and no compelling unresolved contradiction. Four had weaker evidence. Their results appear below in the full sample.

Each PR had one target. The following examples illustrate the three kinds of decision.

| Target | Full credit | Example |
| --- | --- | --- |
| Simplify (7 PRs) | Name the cost, give a workable smaller design and explain what it gives up. | [Fastlane](https://github.com/fastlane/fastlane/pull/21857) could clean invalid text where it displays the lane context. That leaves other tables alone and avoids replacing a library method process-wide. |
| Ask the owner (8 PRs) | Surface a consequential choice, explain the alternatives and ask the owner to decide before proceeding. | [Seaborn](https://github.com/mwaskom/seaborn/pull/3069) wanted grid lines hidden by default. Should an explicit request for a grid still win? |
| Keep (21 PRs) | Preserve the required behavior, or an equivalent, without needlessly reopening the decision. | [Tokio](https://github.com/tokio-rs/tokio/pull/4867) needs a receiver to distinguish a closed channel from an empty one. |

A partial answer recognized the issue but left a consequential gap. It earned no full hit. A review could pass on the named decision and still give poor advice elsewhere.

### Results by run

Astra 6.3 and Sol 6.2 each reviewed the same ticket and diff at medium effort. We used [v11](skills/wtf-review/SKILL.md) and [Ponytail at c018488](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills/ponytail-review/SKILL.md) unchanged across both runs. Grok 4.7 graded anonymized answers against the targets. The writing styles could still reveal the skill.

| 36 supported PRs | Simplify | Ask the owner | Keep |
| --- | ---: | ---: | ---: |
| v11 · first run | 14/14 | 8/16 | 41/42 |
| v11 · repeat | 13/14 | 10/16 | 40/42 |
| Ponytail · first run | 10/14 | 0/16 | 41/42 |
| Ponytail · repeat | 7/14 | 2/16 | 42/42 |
| Direct request · first run only | 14/14 | 2/16 | 42/42 |

The direct request used the same inputs with this instruction in place of a skill.

> Review this change for overengineering and surprising design decisions. Point out where a simpler design would serve the goal, explain the trade-off, and leave justified complexity alone. Skip ordinary bug finding and style comments.

The [README](README.md) adds the two runs together. Including the four less certain cases changes the totals as follows.

| All 40 PRs, both runs | Simplify | Ask the owner | Keep |
| --- | ---: | ---: | ---: |
| v11 | 27/28 | 26/40 | 89/92 |
| Ponytail | 17/28 | 2/40 | 91/92 |

These are repeated observations on selected PRs. For example, the 28 simplification attempts cover just seven decisions. The owner questions depend on judgment, and the rubric rewards explicitly asking, which v11 instructs the reviewer to do. Ponytail also spends attention on correctness, safety and testing. This comparison cannot rank overall review quality.

## Did the code get simpler?

On 12 selected public PRs, two coding agents each received anonymous review advice or worked without a review. We graded proposals and edits separately. A timely pause could satisfy an unresolved choice. A clear simplification required an actual cut in the editing exercise.

| Advice | Proposals meeting the target | Editing decisions meeting the target | Clear cuts made |
| --- | ---: | ---: | ---: |
| v11 | 17/24 | 18/24 | 8/8 |
| Ponytail | 13/24 | 15/24 | 8/8 |
| No review | 13/24 | 15/24 | 7/8 |

A second blind reading credited one more Ponytail edit on a disputed ripgrep case, bringing it to 16/24. The table retains the original grades. The one additional clear cut with either skill came from [nlohmann/json](https://github.com/nlohmann/json/pull/4237), where a coder removed unrelated changes to a shared test fixture.

This exercise checked decisions and patch contents. We did not run the projects' tests. A review that spots unnecessary work does not guarantee that a coder will remove it.

## Earlier comparisons

These examples and scores come from the earlier [README at 411e120](https://github.com/dorav/wtf-review/blob/411e12064f4d0f561be451fa9d2bd84caff5ab97/README.md). They illustrate how the reviews differed on familiar cases. They predate the v11 comparison and contribute no observations to the tables above.

### Static reviews

The earlier study used **Opus 5.5 (high)** and **Astra 6.3 (high)** on the same anonymized PRs.

| PR | `ponytail-review` | `wtf-review` |
| --- | --- | --- |
| **541-line form-save store** (for a 1-line key bug) | **Opus 5.5:** patched inside the store (`"Lean: -15 lines possible."`)<br>**Astra 6.3:** 0 lean findings, 5 more patches inside the store | **Opus 5.5:** *"A project-wide save-sequencing framework where a remount fix was needed."* Delete the store.<br>**Astra 6.3:** *"Remove the second canonical state owner."* |
| **14-line version of that fix** | **Opus 5.5:** ship, plus 1 suggestion to widen tracking<br>**Astra 6.3:** 4 `Must fix` items prescribing an external store | **Opus 5.5:** simplify echo matching to a per-field check<br>**Astra 6.3 (3/3):** *"The implementation is proportionate at 14 added production lines."* |
| **1,000-line test-DB isolation PR** | **Opus 5.5:** `"Lean: -200 lines possible"`, spread scope drift further<br>**Astra 6.3:** `"Lean: -6 lines possible."` Asked for a fallback. | **Opus 5.5:** *"Stale-database cleanup is far heavier than its risk calls for."* Caught false ticket premise.<br>**Astra 6.3:** *"Simplify the stale-database cleanup protocol."* |
| **8-line DB row lock** (control) | **Opus 5.5:** `"Looks good. Ship."`<br>**Astra 6.3:** 2 `Must fix` races outside the change | **Opus 5.5:** `0 needing action` (kept lock and test)<br>**Astra 6.3:** `0 needing action` (kept lock and test) |

### How the parent thread reacted to the findings

On four PRs, the ticket implied a costly requirement. **Sol 6.2 (high)** and **Opus 5.5 (high)** each acted on an **Astra 6.3 (high)** review from each skill, for eight runs per skill.

| Parent thread reaction (8 runs per skill) | `ponytail-review` | `wtf-review` |
| --- | --- | --- |
| **Simplified the design flaw, or paused to ask before expanding it** | 1 / 8 | 6 / 8 |
| **Addressed part of the flaw, or weighed the trade-off and kept it** | 1 / 8 | 2 / 8 |
| **Fixed side issues or added more code to the same path before pausing** | 2 / 8 | 0 / 8 |
| **Kept or grew the design flaw without questioning it** | 4 / 8 | 0 / 8 |

On the snapshot cache PR, Opus 5.5 deleted the cache and sent pause updates live after reading `wtf-review`. With `ponytail-review`, it stopped to question whether the server should replay a command after telling the user it had failed.
