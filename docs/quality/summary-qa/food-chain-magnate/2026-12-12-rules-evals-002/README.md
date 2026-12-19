# Food Chain Magnate · Rules Eval

**2026-12-12-rules-evals-002** · Phoenix, 2026-12-12 · Started 11:27 UTC−07:00 · Bank 1.0

The English Splotter 2015 third printing with modifications covers standard play for two to five, setup, all 18 milestones, the introductory game and its recommended follow-up. The inputs are the [extraction](../../../../../extracted/food-chain-magnate-rules.txt) and local `source_pdfs/food-chain-magnate-rules.pdf` (15 PDF pages, printed pp.1–14 plus cover). No other rulebook, edition, expansion or external clarification was used. The source shows selected components and the full career diagram, without a complete tile or deck catalog. The [map](../../../../rules-evals/food-chain-magnate/coverage.md) records the limits, conflicts and unscored rulings.

## Method

The run began under [method 1](../../../../rules-evals/history.md). Method 2 took effect during discovery at 11:29:35 UTC−07:00 on December 12. Before the first freeze, I linked the printed rules and examples to the [visual inventory](../../../../rules-evals/food-chain-magnate/coverage.md#visual-rules-and-examples) and requested an independent review of it and all scenario premises. The [ledger](coverage-ledger.json) preserves original proposals, decisions and corrections. For example, earlier demand means a product was already advertised. Round 1 X3 became a legality question in Q111.

I used the source and frontmatter before examining the summary body. The initial bank was empty. Every round used a new source-only questioner and a different reviewer with the source, current bank, key and coverage. Unresolved additions reset the streak along with new scored cases.

The [first challenge](coverage-review-01.json) added product identification (Q120) and a Regional Manager uncertainty (U21), and clarified the active managers in Q84 and Q117. The [second challenge](coverage-review-02.json) added the sample road crossing (U22), disambiguated Q44 and linked Q50 to the eternal campaign symbol. Both reopened discovery. A later round added the question of identifying reserve choosers (U23). The [third challenge](coverage-review-03.json) checked the entire expanded bank after three more rounds with no additions. The 20 rounds examined 565 player proposals, plus reviewer findings. The final set has **124 scored questions and 23 unresolved cases**. No previous freeze existed.

| Round | Checked including addenda | New scored | New unresolved | Zero streak |
| --- | --- | --- | --- | --- |
| 1 | 131 | 114 | 13 | 0 |
| 2 | 61 | 3 | 1 | 0 |
| 3 | 31 | 2 | 2 | 0 |
| 4 | 32 | 0 | 3 | 0 |
| 5 | 36 | 0 | 1 | 0 |
| 6 | 25 | 0 | 0 | 1 |
| 7 | 35 | 0 | 0 | 2 |
| 8 | 25 | 0 | 0 | 3 |
| C1 | 4 | 1 | 1 | 0 |
| 9 | 25 | 0 | 0 | 1 |
| 10 | 25 | 2 | 0 | 0 |
| 11 | 23 | 2 | 0 | 0 |
| 12 | 20 | 0 | 0 | 1 |
| 13 | 14 | 0 | 0 | 2 |
| 14 | 19 | 0 | 0 | 3 |
| C2 | 3 | 0 | 1 | 0 |
| 15 | 7 | 0 | 0 | 1 |
| 16 | 20 | 0 | 0 | 2 |
| 17 | 19 | 0 | 1 | 0 |
| 18 | 14 | 0 | 0 | 1 |
| 19 | 10 | 0 | 0 | 2 |
| 20 | 12 | 0 | 0 | 3 |

## Blind testing and repair

The [frozen questions](questions.json), [fixed key and grading standard](answer-key.json) and [baseline manifest](input-manifest.json) precede any repair. Each iteration stores its own input hashes, exact snapshot, question copy, both original responses, grades, validation and provenance. Grade rows use zero-based JSON pointers relative to the results file. Every requested part must be supported. A missing or guessed fact is partial and a contradictory ruling is incorrect.

Every reader had a fresh context with no inherited conversation and the same instructions, differing only in assigned output. Access was limited by instructions on the shared filesystem to the two frozen inputs. Model and effort used inherited defaults throughout. The available runtime reports do not independently identify either setting.

| Iteration | Reader A | Reader B | Evidence |
| --- | --- | --- | --- |
| iteration-01 | [33/124](iteration-01/reader-a.json) | [34/124](iteration-01/reader-b.json) | [Snapshot](iteration-01/summary-snapshot.md) · [Grades](iteration-01/results.json) · [Checks](iteration-01/validation.json) |
| iteration-02 | [124/124](iteration-02/reader-a.json) | [124/124](iteration-02/reader-b.json) | [Snapshot](iteration-02/summary-snapshot.md) · [Grades](iteration-02/results.json) · [Checks](iteration-02/validation.json) · [Patch](iteration-02/summary-changes.patch) · [Audit](iteration-02/source-audit.json) |

The baseline had 88 partial and 3 incorrect answers from A, 87 partial and 3 incorrect from B. The summary overextended recruiting discounts (Q28), left out forced dismissal of a busy marketeer (Q49) and suggested retroactive eternal campaigns (Q52). The original already supported the excess-staff result in Q22, which A left open. Per-answer reasons distinguish ambiguities, contradictions and evidence limits.

The [revised summary](../../../../../rules/F/food-chain-magnate.md) restores setup and reserve tables, staffing and career paths, campaign and buyer limits, restaurant timing, mandatory sales and payroll, earnings, milestone exceptions and both introductory configurations. Detailed procedures take precedence over the menu’s abbreviated cleanup reminder and the salary example’s stray phase number. The [coverage map](../../../../rules-evals/food-chain-magnate/coverage.md#unresolved-cases-excluded-from-scoring) explains uncertainties left outside the bank.

## Result

**Both fresh readers passed 124/124 with no unsupported answers.** This is a pass on the fixed bank for this edition. The [independent audit](iteration-02/source-audit.json) reported PASS with no findings. [Validation](iteration-02/validation.json) confirmed the source hashes, question and key hashes, reader and grade IDs, JSON pointers, snapshot equality, targeted summary validation and scoped whitespace check.

The audited summary SHA-256 is `70fe9bcab2efb246e2b245f21ed8e6f64c0add746c15420451985a639f22e8de`. The verification fields and banner were preserved. Shared tracking and stamping remain with the coordinator. A later change to the bytes would require another exact-file check.
