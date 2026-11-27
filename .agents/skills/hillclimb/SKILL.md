---
name: hillclimb
description: Optimize an agent prompt against a user-chosen metric by benchmarking the original, testing revisions, and keeping measured improvements. Use when the user wants to tune an agent prompt or improve its eval scores.
---

# Hillclimb an agent prompt

## Choose what to optimize

Locate the current prompt and any existing evaluation harness or examples. Ask the user which **single primary metric** to optimize unless they already supplied one. Ask whether higher or lower is better if unclear. Suggest options tied to the task, such as test pass rate, median latency, or average token cost. If the user gives a goal like “better answers,” help them turn it into a score with clear criteria. Start the loop as soon as the metric and any missing prerequisites are resolved.

Define the scoring rule, aggregation, and any required behavior that must pass separately, such as valid output format or correct tool use. Keep required behavior from the original prompt unless the user changes it. Use any target, improvement threshold, or run budget the user provides. Read the reference for the evaluation setup you have:

- [Existing evaluator](references/existing-evaluator.md) when a test suite, benchmark, or repeatable command can score the prompt.
- [Build an evaluation](references/build-evaluation.md) when examples or a rubric need to be turned into a repeatable evaluation.

If execution or scoring is unavailable, ask for the smallest missing input, such as a runner command or scored baseline and candidate outputs. You can suggest a provisional revision from qualitative review. Label it as untested and leave scores unset.

## Run the loop

1. **Benchmark.** Budget for the baseline and any reserved-case comparison before choosing how many revisions to attempt. Preserve the original prompt and score it on the tuning cases first. Make it the initial best-scoring prompt. Keep the model, tools, settings, cases, and scoring rule fixed across comparisons. Run each case with fresh conversation state and an equivalent starting environment. Stop if the original already meets the target.
2. **Revise.** Use observed failures or expensive behaviors to pick one hypothesis. Make a focused change to the best-scoring prompt and record what it should improve.
3. **Score and decide.** Run the candidate on the same tuning cases. Adopt it only if the primary metric improves beyond any agreed threshold and all required checks pass. Keep the previous prompt on ties, regressions, or invalid runs. Retry recoverable evaluation errors within budget and distinguish runner failures from measured task failures.
4. **Repeat.** Use the latest results to choose the next change. Stop when the target is met, the budget runs out, or two consecutive candidates produce no accepted improvement. If the user gives no budget, try up to three candidate revisions.
5. **Verify.** If there are reserved cases and a candidate won on tuning, compare that candidate with the original on those cases once. Keep reserved-case results out of revision decisions. Apply the same acceptance rule before recommending the candidate. If verification fails, recommend retaining the original for this run. If there are no reserved cases, report that the result is tuning-only.

## Deliver the result

Return the recommended prompt or diff, the original and recommended scores, and a short trial log with the score and decision for each revision. Include verification results, any measurement limits, and why the loop stopped. If no revision qualified, return the original and explain what the trials showed. Apply the winning revision to the working prompt when the user asked to edit it.
