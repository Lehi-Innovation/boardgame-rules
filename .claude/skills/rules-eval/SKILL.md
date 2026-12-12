---
name: rules-eval
description: Build a comprehensive set of board game rules questions with independent question and coverage agents, then test and improve the summary against the rulebook. Use for rules evals and coverage audits. Skip for individual gameplay questions.
---

# Rules Eval

Run the [Rules Eval workflow](../../../docs/rules-evals/README.md) from the repository root for the requested game or slug. In Claude Code the arguments are `$ARGUMENTS`.

Coordinate the agents, verify sources, grade the answers and edit the summary.

1. Run the discovery loop in the workflow, even for an existing set. In each round, dispatch a fresh [questioner](../../../docs/rules-evals/questioner.md) without the list. Dispatch a **different agent** as [coverage reviewer](../../../docs/rules-evals/coverage-reviewer.md) to compare every candidate against the current list. Merge distinct cases before the next round.
2. Continue until **three consecutive complete rounds add no new questions** and the rulebook coverage check is complete. Reset the count to zero on any addition, including a newly unresolved question. There is no question limit.
3. Follow the [summary QA guide](../../../docs/quality/summary-qa/README.md) for the independent coverage challenge, frozen inputs and evidence. Dispatch **two fresh readers** per iteration, each with only the snapshot and questions, without inherited history. Grade both complete responses. Repair and retest until both pass the entire bank. Dispatch a separate source auditor for the final text.

If the required agents are unavailable or a round is interrupted, report the last complete round and pending work. Never substitute self-review for an independent check.

By default, save the reusable questions, key and coverage record, fix verified gaps in the summary and retest. For `--check-only`, run the same discovery and baseline in memory. Report coverage, results and proposed corrections without writing files.
