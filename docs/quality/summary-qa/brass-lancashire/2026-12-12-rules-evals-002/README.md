# Brass: Lancashire · 2026-12-12-rules-evals-002

The run began 2026-12-12 at 11:27:52 Phoenix (UTC−07:00) under method 1. [Method 2](../../../../rules-evals/history.md) took effect at 11:29:35 during discovery. Before freezing any inputs, I added a [page-by-page inventory and premise corrections](../../../../rules-evals/brass-lancashire/coverage.md#printed-pages-and-visual-check). A [fresh challenger](coverage-review-01.json) checked the visuals, all scenario premises and the rulings against the source. The first freeze and all tests use method 2 and bank **2026-12-12-rules-evals-002.v1**.

The supplied English Roxley 2018 edition, BGG 28720, covers the Full Map game for 2–4 players, the introduction, both Classic options and the historical Community two-player setup. I used all 12 printed pages of the local PDF and the [extraction](../../../../../extracted/brass-lancashire-rules.txt). The booklet contains setup and variants. The historical profiles supply no rules. No separate setup guide, campaign, Automa, expansion, online clarification or later edition is included.

## Discovery

[Questions](questions.json) · [Fixed key](answer-key.json) · [Round ledger](coverage-ledger.json) · [Original hashes](input-manifest.json)

There was no prior bank. Only summary metadata was inspected during discovery. Each of the 27 [rounds](../../../../rules-evals/brass-lancashire/coverage.md) used a fresh source-only questioner and a different reviewer. All 667 proposals were checked. The ledger preserves the original candidates, decisions, rationales and additional reviewer or map cases.

Starting from zero, the bank reached **173 scored questions** plus **21 [open issues](../../../../rules-evals/brass-lancashire/coverage.md#unresolved-and-excluded-from-scoring)** outside grading. They include the missing Rail hand procedure, Classic three-player count conflict and ambiguous introductory scoring. Additions including open issues from rounds 1–27 were

`150, 9, 5, 1, 6, 2, 0, 6, 1, 1, 1, 0, 0, 4, 1, 1, 3, 1, 0, 0, 1, 0, 0, 1, 0, 0, 0`.

Q45 and Q136 were corrected before the freeze because a stocked Works cannot normally coexist with an Iron Market vacancy. Q159 tests why. Rounds 25–27 checked 16, 16 and 14 proposals without additions. The challenger found no new ruling or unresolved case. I applied the suggested Q64 clarification so neither endpoint touches a Link owned by the acting player. The key stayed fixed. The streak stayed at three with no post-challenge rounds.

## Reader results

Each cell gives correct / partial / incorrect out of 173. The grade tables link each ID to its own question, key and raw response by zero-based JSON pointer. Each partial or incorrect grade and any disagreement with a reader's label has a reason.

| Iteration | Reader A | Reader B | Evidence |
|---|---:|---:|---|
| [01](iteration-01/summary-snapshot.md) | [55 / 116 / 2](iteration-01/reader-a.json) | [54 / 115 / 4](iteration-01/reader-b.json) | [grades](iteration-01/results.json) · [checks](iteration-01/validation.json) · [model](iteration-01/model-provenance.json) |
| [02](iteration-02/summary-snapshot.md) | [173 / 0 / 0](iteration-02/reader-a.json) | [173 / 0 / 0](iteration-02/reader-b.json) | [grades](iteration-02/results.json) · [checks](iteration-02/validation.json) · [model](iteration-02/model-provenance.json) · [changes](iteration-02/summary-changes.patch) · [audit PASS](iteration-02/source-audit.json) |
| [03](iteration-03/summary-snapshot.md) | [173 / 0 / 0](iteration-03/reader-a.json) | [173 / 0 / 0](iteration-03/reader-b.json) | [grades](iteration-03/results.json) · [checks](iteration-03/validation.json) · [model](iteration-03/model-provenance.json) · [changes](iteration-03/summary-changes.patch) · [audit PASS](iteration-03/source-audit.json) |

Both baseline readers applied the incorrect town-wide Canal limit. Reader B treated space 10 as level 10 and counted trade arrows instead of Link symbols. Most lost credit was for absent rules. Some answers were cautious despite usable text, such as A's interruption ruling (Q149, accepted) and B's unresolved final Develop (Q156, partial). Unsupported applications, including the baseline timing of paired rails in Q114, earned no full credit.

The [revised summary](../../../../../rules/B/brass-lancashire.md) distinguishes income spaces and levels, personal networks and transport, and trade and scoring icons. It restores player-specific limits, card and market setup, production, consumption, replacement and borrowing procedures, sale order, scoring, the mat values and the printed variants.

## Checks

Iteration 02 passed both readers and its [source audit](iteration-02/source-audit.json) before stamping at SHA-256 `2c5dab77ea1cdb3fa9ed49d5b4333b95741904368efc329584a8b5a3a3dec18b`. The coordinator then changed only the verification fields and banner. The [stamp patch](iteration-03/summary-changes.patch) reproduces the exact third snapshot.

**Iteration 03 passed both readers at 173/173 and a fresh [source audit](iteration-03/source-audit.json) with no findings.** Both new readers supplied supported answers throughout. The auditor checked the stamped file against the complete local booklet without the bank or reader responses. The full mat embedded in PDF sheet 3, image 320, confirms all 18 buildable levels including the cropped Mine column.

The [stamped inputs](iteration-03/input-manifest.json) retain byte-identical questions, key and sources. The final snapshot matches the canonical file at SHA-256 `6e766ec338d47c15e1cc8f42e31d957e9c5292486417acc805e7ce3f8a43220c`. All earlier iterations and discovery evidence were preserved. I checked all 173 response and grade IDs per reader per iteration, all 3,114 pointer targets, source and output hashes, and the round table against its decisions. The single-file validator and whitespace check passed.

New readers for every test used `fork_turns="none"` with identical two-file instructions and the inherited model and effort defaults. Actual runtime settings were unavailable for confirmation. Isolation used separate contexts and instructions on a shared filesystem. These results apply to the stated bank and source scope.

The original manifest records the pre-edit canonical input. Its summary is retained in iteration 01. Each iteration manifest fingerprints its own snapshot and questions plus the same key, PDF and extraction. Iteration 03 preserves the verification fields and banner applied by the coordinator.
