# No Thanks! rules evaluation

**Both independent readers answered 52/52 correctly on the [published summary](../../../../../rules/N/no-thanks.md).** The [final source audit](iteration-02/source-audit.json) found no errors or omissions. The evaluation covers the [Mayfair v1.0 rulebook](../../../../../extracted/no-thanks-rules.txt), including Hidden Tiger and Amigo.

## Results

Each cell lists correct, partial and incorrect answers in that order. The same [questions](questions.json) and [answer key](answer-key.json) were used for both iterations. Each reader had a fresh context and received only its frozen summary and questions. The evaluator graded all requested parts of every response.

| Summary | Reader A | Reader B | Independent audit | Evidence |
| --- | --- | --- | --- | --- |
| [Current main before repair](iteration-01/summary-snapshot.md) | [47 / 4 / 1](iteration-01/reader-a.json) | [48 / 4 / 0](iteration-01/reader-b.json) | [MINOR](iteration-01/source-audit.json) | [Grades](iteration-01/results.json) |
| [Revised and stamped](iteration-02/summary-snapshot.md) | [52 / 0 / 0](iteration-02/reader-a.json) | [52 / 0 / 0](iteration-02/reader-b.json) | [PASS](iteration-02/source-audit.json) | [Grades](iteration-02/results.json) |

Both baseline readers missed the recommended age (Q12), placement of the draw deck and active card (Q14), optional overlap of consecutive cards (Q25), and increasing risk when several cards are needed to bridge a gap (Q26). The first audit also flagged the wording on card layout.

Reader A thought a player with no tokens could be forced to take twice in a row (Q46). The player who passes to you always adds a token. The revised text makes that consequence explicit and clarifies that taking continues the same turn. The [changes](iteration-02/summary-changes.patch) retain the worked scoring example. The [independent audit before stamping](pre-stamp/source-audit.json) cleared the revised rules. A fresh pair and another auditor then tested the exact stamped bytes. All five earlier misses passed, with no regressions.

## Coverage and limits

The [coverage map](../../../../rules-evals/no-thanks/coverage.md) records 208 proposals across six rounds. Each round had a fresh questioner and a separate coverage reviewer. The last three rounds found no additions. See the [decision ledger](coverage-ledger.json) and [independent challenge](coverage-review.json). Questioners worked from the source. The evaluator had also seen an earlier summary during expansion. The pilot on that earlier summary is separate from these two iterations.

Four questions remain outside the score because the source supplies no ruling. They concern simultaneous gifts when choosing the first player, tied final totals, combining the two variants and revealing an unused Hidden Tiger card. Passing this set establishes performance on the 52 verified cases.

## Verification

The [initial fingerprints](input-manifest.json), [baseline validation](iteration-01/validation.json) and [final validation](iteration-02/validation.json) cover the source, questions, answer key, responses, scores and summary snapshots. The final file matches the tested snapshot byte for byte. All 170 project tests passed, as did structural validation, the content quality check and the catalog check for 1,676 summaries.

Readers inherited the default model settings. The [baseline](iteration-01/model-provenance.json) and [final](iteration-02/model-provenance.json) metadata record the parent session's model and effort. Per-reader runtime settings were unavailable for independent confirmation.
