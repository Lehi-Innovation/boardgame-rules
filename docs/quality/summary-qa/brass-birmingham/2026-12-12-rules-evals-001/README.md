# Brass: Birmingham rules evaluation · 2026-12-12

**PASS** on the fixed 2026-12-12-v1 regression set. Both fresh readers answered all 94 scored questions correctly on the [stamped summary](../../../../../rules/B/brass-birmingham.md). A separate [gameplay audit](iteration-03/source-audit.json) passed those exact bytes with no findings.

## Scope and discovery

The local English Roxley living rulebook ©2018 has no printed revision number. The evaluator read the [extraction](../../../../../extracted/brass-birmingham-rules.txt) and all seven sheets of `source_pdfs/brass-birmingham-rules.pdf` before reading the summary body. Coverage includes all printed base procedures for 2–4 players and the introductory game. Deluxe changes the money components. The PDF restores symbols, table values and clipped sentences. Written setup step 6 and the reset on page 7 settle a misplaced barrel in the setup picture.

The bank started empty. Eleven fresh questioners proposed 457 cases, and eleven other reviewers checked them and proposed 25 more. The [ledger](discovery.json) preserves decisions and matches. Scored additions by round were 77, 12, 2, 1, 0, 0, 1, 1, 0, 0, 0. Open additions were 7, 2, 2, 0, 1, 0, 0, 0, 0, 0, 0. The final three rounds added nothing. A [fresh coverage challenge](coverage-review.json) found no further gaps. This tests the fixed bank and does not establish exhaustive coverage.

The [rule map and 12 unscored questions](../../../../rules-evals/brass-birmingham/coverage.md) explain limitations including Rail dealing, removed pieces, excess beer, local supply and final introductory income. The reusable [prompts](../../../../rules-evals/brass-birmingham/questions.md) and [cited key](../../../../rules-evals/brass-birmingham/key.md) match the frozen [questions](questions.json) and [answer key](answer-key.json). The [manifest](input-manifest.json) records the baseline and source hashes.

## Results

Each cell gives **correct / partial / incorrect** out of 94. The evaluator compared every answer and its evidence with the same key, including calculations and each requested part. A reader’s support label alone did not determine its grade.

| Frozen input | Reader A | Reader B | Evidence |
| --- | --- | --- | --- |
| [01 Original](iteration-01/summary-snapshot.md) | [20 / 72 / 2](iteration-01/reader-a.json) | [18 / 74 / 2](iteration-01/reader-b.json) | [Grades](iteration-01/results.json) · [Inputs](iteration-01/input-manifest.json) · [Checks](iteration-01/validation.json) |
| [02 Repaired](iteration-02/summary-snapshot.md) | [94 / 0 / 0](iteration-02/reader-a.json) | [94 / 0 / 0](iteration-02/reader-b.json) | [Grades](iteration-02/results.json) · [Inputs](iteration-02/input-manifest.json) · [Checks](iteration-02/validation.json) |
| [03 Stamped](iteration-03/summary-snapshot.md) | [94 / 0 / 0](iteration-03/reader-a.json) | [94 / 0 / 0](iteration-03/reader-b.json) | [Grades](iteration-03/results.json) · [Inputs](iteration-03/input-manifest.json) · [Checks](iteration-03/validation.json) |

Both original readers repeated the wrong starting income and called the final draw a shared win. Most misses came from incomplete rules. The [repair](iteration-02/summary-changes.patch) distinguishes space 10 from income level 0, gives the actual tie result and covers setup by count, action and card timing, network membership, resource priority, mat and Market rules, income shortfalls, era transitions and introductory scoring. In iteration 02, Reader B’s Q66 note about U07 lies outside the scored question.

After the [iteration 02 audit](iteration-02/source-audit.json) passed, the coordinator updated the [verification fields and banner](iteration-03/summary-changes.patch). The gameplay text stayed byte-identical. The third pair answered every question from the stamped file without unsupported guesses or missing facts. No further repairs were needed.

Each iteration used two fresh readers with `fork_turns="none"`. Each reader could use only the shared snapshot and questions and wrote only its own response. All launches requested the same inherited defaults. The actual model and reasoning effort could not be confirmed. See the provenance records for [01](iteration-01/model-provenance.json), [02](iteration-02/model-provenance.json) and [03](iteration-03/model-provenance.json). Each independent auditor saw only that iteration’s snapshot and the full local sources.

## Verification

All six answer sets and their grades contain each ID exactly once. The frozen questions, key, source hashes and earlier evidence are unchanged. Each grade matches the original answer and key entry. Both patches reproduce the recorded changes. Targeted `scripts.validate` and `git diff --check` passed.

| Audited snapshot | SHA-256 |
| --- | --- |
| 02 Repaired | `2f5c23c845ddff5f5b0020199cca261679bc7d2637139e333f673746d33fcb2e` |
| 03 Stamped, identical to the canonical rules file | `e5cbacad045fa975e6566452452764a5cae894d0a2167e0d32488332ca9c0a12` |

The pre-existing front matter groups Wallace, Brown and Tolman under designer. The booklet credits Wallace for design and Brown and Tolman for development. The evaluation left bibliographic metadata unchanged. See [status](status.json).
