# Crokinole Rules Eval

Run `2026-12-12-rules-evals-002` began on 2026-12-12 at 11:27 UTC−07:00 (Phoenix). The local *Crokinole – Rules* credits Erik Arnenson, boardgames.about.com, with no edition number. This run covers the two-page basic rules for singles and partnerships, the optional omission of outer-zone removal, the board diagram and the scoring example. The reference to a championship concerns that one rule. No other regional rules, separate setup, solo or campaign material were supplied or imported.

I read the [extraction](../../../../../extracted/crokinole-rules.txt) and both pages of `source_pdfs/crokinole-rules.pdf` before reading the summary body. Only the original frontmatter was used for identification. The PDF restored the missing 4 in Setup and the board diagram. The [inventory and map](coverage.md) link each decision to a case. The reusable [questions](../../../../rules-evals/crokinole/questions.md), [key](../../../../rules-evals/crokinole/key.md) and [coverage](../../../../rules-evals/crokinole/coverage.md) are also available.

## Reader scores

| Snapshot and grades | Reader A correct / partial / incorrect | Reader B correct / partial / incorrect |
|---|---|---|
| [01 original](iteration-01/results.json) | 44 / 15 / 0 | 43 / 16 / 0 |
| [02 revised](iteration-02/results.json) | 59 / 0 / 0 | 59 / 0 / 0 |
| [03 stamped](iteration-03/results.json) | 59 / 0 / 0 | 59 / 0 / 0 |

The [revision](iteration-02/summary-changes.patch) identifies the edition and supported player counts, team colors, diagram and line markings. It clarifies seat contact, edge placement, ricochets, valid 20s and displaced discs. It includes the optional anti-hiding rule, the exact rebound condition, the scoring example and the win check. It removes the claim that disc exhaustion ends the round. The sheet does not give that trigger.

On the original, both readers left gaps in setup, the diagram and the option. Correct outcomes lacking clear textual support also received partial, including ricochets off another disc (Q26) and the radial marking (Q47). Both repeated the unsupported round trigger on Q42. The second reader also qualified removal after a later knock-in (Q34). These gaps reflected missing, ambiguous or unsupported summary text. I found no separate reader-only error. The [grades](iteration-01/results.json) distinguish these summary issues from the answers themselves.

## Coverage and method

This run started under method 1. [Method 2](../../../../rules-evals/history.md) took effect at 11:29:35 UTC−07:00 on December 12, 2026 during discovery. Before the first freeze, I mapped the visuals and examples by page. The [independent challenge](coverage-review-01.json) checked every question, ruling and open issue for coverage and feasible premises. I applied its clarifications to Q14, Q47, U12 and U21. [Originals and revisions](premise-corrections.json) include earlier corrections. No addition resulted from the challenge, so no post-challenge discovery round or replacement benchmark was needed.

The new bank started at 0 scored and 0 unresolved. [All 19 discovery rounds](coverage.md#discovery) used 19 independent questioners and 19 different reviewers. The [ledger](coverage-ledger.json) records all 583 proposals plus reviewer and map findings. Rows marked R or M are additional findings, excluded from the proposal count.

The last addition was U31 in round 16. Rounds 17, 18 and 19 checked 20, 25 and 36 proposals respectively without additions. The consecutive count ended at three.

Bank `crokinole-v1` has 59 scored questions. The [31 unresolved questions](coverage.md#questions-the-sheet-leaves-open) include the round-ending trigger, partner-only relays, credit for an opponent’s disc knocked into the hole and competing removal instructions. These are excluded from every reader score.

## Reproduction

[Original input hashes](input-manifest.json) cover the initial summary, PDF, extraction, [questions](questions.json) and [fixed key](answer-key.json). Each iteration retains hashes, the exact snapshot and questions, both raw answers, grades with zero-based JSON pointers, provenance and validation. The root summary hash describes the baseline retained in [iteration 01](iteration-01/summary-snapshot.md). The original path now contains the stamped revision.

Each reader started with `fork_turns="none"`. [Pair 1](iteration-01/model-provenance.json), [pair 2](iteration-02/model-provenance.json) and [pair 3](iteration-03/model-provenance.json) used identical instructions and requested the inherited default model and effort. The runtime did not confirm either setting. Access to two inputs and one output was limited by instructions, without separate filesystem isolation. I graded every response against the frozen key and required support from the snapshot. A missing fact or abstention earns partial, a contradictory ruling earns incorrect, and only complete supported answers earn correct.

## Stamped retest

The [iteration 02 audit](iteration-02/source-audit.json) passed with no findings. The coordinator then stamped the summary on December 12, 2026. The [diff](iteration-03/summary-changes.patch) changes only the verification fields and banner. The rules body is byte-identical to iteration 02.

Two fresh readers each answered all 59 questions correctly using the [stamped snapshot](iteration-03/summary-snapshot.md). All 118 answers were supported. A separate [source auditor](iteration-03/source-audit.json) checked that snapshot against both local sources and returned PASS with no findings. No further repair was needed.

The [iteration 03 manifest](iteration-03/input-manifest.json) records the unchanged questions, key and sources. The snapshot matches the [canonical summary](../../../../../rules/C/crokinole.md) at SHA-256 `f07ea4367a4f25ec0c70800055ac39918f79728db8a5f488ddf19e46f0ce3d9e`.

[Baseline](iteration-01/validation.json), [revision](iteration-02/validation.json) and [stamped checks](iteration-03/validation.json) cover all 354 responses and grade pointers. The earlier iteration files retained their original hashes. Targeted `scripts.validate` and scoped `git diff --check` passed. This result covers the fixed bank and the supplied edition.
