# Concordia · 2026-12-12-rules-evals-002

The run began at 11:27 Phoenix (UTC−07:00) on 2026-12-12 with method 1. [Method 2](../../../../rules-evals/history.md) took effect at 11:29:35 that day during discovery. Before freezing bank v1, we indexed the illustrations, checked the example premises, retained corrected originals and had a fresh reviewer challenge both checks. See the [visual inventory and adjustments](../../../../rules-evals/concordia/coverage.md) and [independent challenge](coverage-review-01.json). No method 1 bank was frozen.

## Scope

[Concordia](../../../../../rules/C/concordia.md). The PD-Verlag / Rio Grande Games edition label comes from project frontmatter. The pages do not identify the publishers. We checked all four pages of the English base Game Rules (local file `source_pdfs/concordia-rules.pdf`) and [600 lines of extracted text](../../../../../extracted/concordia-rules.txt), including both maps, optional intermediate scoring and the deck IV correction. No other edition, expansion or supplement. The listed quick intro and history booklet are absent. Setup coverage stops at the details in these pages. Art supplies the food label, prices, market symbols, card markings and production order. The evaluator used the frontmatter to identify the game and withheld the summary body during discovery.

## Coverage

Bank `concordia-2026-12-12-rules-evals-002-v1` began empty. 16 fresh questioner and reviewer pairs checked 417 original prompts. The [round ledger](coverage-ledger.json) retains each candidate, decision, IDs and reason. The [reusable map](../../../../rules-evals/concordia/coverage.md) records each streak and the 18 uncertainties excluded from both scores. The first [challenge](coverage-review-01.json) reopened discovery for Q78, covering another copy of the same Senator and who keeps it. After three further complete rounds without additions, the [second challenge](coverage-review-02.json) checked the whole revised bank and its premises.

Additions by round (scored + unresolved), with the independent challenge shown in sequence, were 66+14, 5+1, 1+1, 1+0, 0+1, 0+1, 1+0, 0+0, 1+0, 2+0, 0+0, 0+0, 0+0, C01 (1+0), 0+0, 0+0, 0+0. Final streak 3. The [frozen questions](questions.json) and [fixed key](answer-key.json) contain 78 matched IDs. See the [initial manifest](input-manifest.json), [player questions](../../../../rules-evals/concordia/questions.md) and [cited rulings](../../../../rules-evals/concordia/key.md).

## Blind readings

Scores list correct / partial / incorrect. Two new agents per iteration used the same two files with no inherited history. Only their output paths differed. Readers used the inherited default model and reasoning settings without overrides. Effective model and effort were unavailable for independent confirmation. Isolation was by context and instruction within the shared checkout.

| Grades | A | B | Source audit | Summary hash prefix |
|---|---|---|---|---|
| [iteration-01](iteration-01/results.json) | 55 / 22 / 1 | 57 / 20 / 1 | — | [`facf7899c741`](iteration-01/input-manifest.json) |
| [iteration-02](iteration-02/results.json) | 78 / 0 / 0 | 78 / 0 / 0 | PASS | [`84b4e06489ea`](iteration-02/input-manifest.json) |
| [iteration-03](iteration-03/results.json) | 78 / 0 / 0 | 76 / 0 / 2 | [PASS](iteration-03/source-audit.json) | [`29f24a1cec69`](iteration-03/input-manifest.json) |
| [iteration-04](iteration-04/results.json) | 78 / 0 / 0 | 78 / 0 / 0 | [PASS](iteration-04/source-audit.json) | [`29f24a1cec69`](iteration-04/input-manifest.json) |

The original “exactly 1” made both readers require a Consul purchase. Both lacked the Diplomat cost correction, bank payment details, precise pass timing, full awards for tied intermediate places, and several pictured facts. Both relied on an unverifiable starting list (Q04, U05). The fixed rubric treats unsupported material or abstention as partial and contradictions as incorrect. Remaining examples of cautious reading include A withholding the continued use of cloth after valuation and B declining to infer mixed recruits. The grades link each response and key entry with zero-based JSON pointers.

The [repair](iteration-02/summary-changes.patch) removes the unsupported deal and opening deployment, clarifies hand growth, ownership and copying, movement, optional actions, costs, payment destinations, row timing, supply, storage and Magnus. The reference tables now show the printed goods, city costs, Specialist pairings, display surcharges and illustrated gods. The scoring section explains the collection, order, ties and full intermediate awards.

A [separate source auditor](iteration-02/source-audit.json) checked the revised bytes and all four source pages without access to the questions, key or responses. See the [original](iteration-01/validation.json) and [retest checks](iteration-02/validation.json) for hashes, ID and pointer checks, targeted validation and whitespace checks. Reader identities and runtime limits are in the [first](iteration-01/model-provenance.json) and [second](iteration-02/model-provenance.json) provenance files. Each iteration retains the exact snapshot, questions and original answers.

## Stamped summary retest

The coordinator [updated the verification fields and banner](iteration-03/summary-changes.patch) after iteration 02. The rules text, questions, key and local sources stayed identical. In iteration 03 [reader B](iteration-03/reader-b.json) answered the cash question with the production ruling and vice versa. Q20 and Q21 were both graded incorrect under their submitted IDs. The summary already separates these choices, so the next pair read exactly the same bytes. See the [iteration 03 validation](iteration-03/validation.json) and [reader provenance](iteration-03/model-provenance.json).

Two fresh readers [A](iteration-04/reader-a.json) and [B](iteration-04/reader-b.json) each scored 78/78 on the [stamped snapshot](iteration-04/summary-snapshot.md). A separate [source audit](iteration-04/source-audit.json) passed with no findings. The [final validation](iteration-04/validation.json) covers the grade pointers, original evidence, source hashes and exact match to the current file. [Reader provenance](iteration-04/model-provenance.json) records the independent contexts and unconfirmed runtime settings. This pass applies to the fixed v1 bank for the stated edition.

The tested SHA-256 is `29f24a1cec695261a89a8c9d896aadbadda55a211cf27fe8e2d6203c3a647f7c`.
