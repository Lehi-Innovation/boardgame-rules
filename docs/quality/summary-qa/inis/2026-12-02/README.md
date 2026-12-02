# Inis rules-summary QA

**Passed in 5 of at most 20 iterations.** Both independent readers answered 39/39 questions correctly from the exact final summary. The independent source audit passed with zero findings.

The repository had registered Inis but had no summary or rulebook extract. This run added both using the July 2016 Matagot English base-game rulebook for 2–4 players, including the Discovery setup and the card effects printed in the rulebook. The scope excludes expansions, later editions and card effects absent from the source. [Publisher rulebook PDF](https://cdn.1j1ju.com/medias/46/41/fc-inis-rulebook.pdf)

## Iterations

Scores are correct / partial / incorrect. Each iteration used two fresh readers who received only the frozen summary and questions. The two readers used the same model within each iteration and high reasoning effort throughout. Model and reasoning settings are recorded from the launch requests. The environment did not expose independent per-agent runtime metadata for confirmation.

| Iteration | Bank and size | Reader model requested | Reader A | Reader B | Independent source audit |
| --- | --- | --- | --- | --- | --- |
| [1](iteration-01/results.json) | v1 · 20 | `gpt-6-luna` | 16 / 3 / 1 | 17 / 3 / 0 | [MINOR](iteration-01/source-audit.json) |
| [2](iteration-02/results.json) | v1 · 20 | `gpt-6-luna` | 18 / 2 / 0 | 18 / 2 / 0 | [PASS](iteration-02/source-audit.json) |
| [3](iteration-03/results.json) | v1 · 20 | `gpt-6-luna` | 18 / 1 / 1 | 17 / 3 / 0 | [PASS](iteration-03/source-audit.json) |
| [4](iteration-04/results.json) | v3 · 39 | `gpt-6-luna` | 34 / 4 / 1 | 37 / 2 / 0 | [PASS](iteration-04/source-audit.json) |
| [5](iteration-05/results.json) | v3 · 39 | `gpt-6.1-sol` | 39 / 0 / 0 | 39 / 0 / 0 | [PASS](iteration-05/source-audit.json) |

The first audit identified a missing printed example for Ogma’s Eloquence. Subsequent edits clarified setup adjacency and starting order, the complete draft at each player count, card discard destinations, Deed allocation, and the token reset and continuation after a tied victory check. Iteration 4 asked both readers to check their answers for omissions and contradictions before saving. The final revision made the Sanctuary draw and the conditional withdrawal into a pending clash explicit. Starting in iteration 5, fresh gpt-6.1-sol readers used the unchanged expanded bank and grading standard after Luna repeatedly omitted or contradicted rules stated in the summary. Scores across the switch also reflect summary edits.

## Coverage

The evaluator wrote the 20 original questions and their source-backed key before writing the summary. Two expansion versions carried those original entries forward unchanged. The first expansion reached 37 questions. The next added two printed targeting cases following an independent review. Two focused passes found no further distinct material additions. The final independent coverage review supported working saturation within the stated source scope.

- [Original 20 questions](questions.json) and [answer key](answer-key.json)
- [37-question expansion and coverage review](coverage-expansion-01/coverage-review.json)
- [Final 39 questions](coverage-expansion-02/questions.json) and [answer key](coverage-expansion-02/answer-key.json)
- [Coverage map and rejected candidates](coverage-expansion-02/coverage-ledger.json) and [independent coverage review](coverage-expansion-02/coverage-review.json)

## Verification

The two-player setup interlocks only the two starting tiles. The English rulebook’s general adjacency requirement cannot be met with two tiles. The summary follows the detailed Season cleanup and Assembly redistribution for Advantage cards. The rulebook gives inspection permissions for the two discard piles and is silent about inspecting separately placed facedown Advantage cards. [Final source audit](iteration-05/source-audit.json)

The final snapshot and canonical summary match byte for byte. Frozen input hashes, inherited question and key entries, raw response IDs, and detailed grades were verified. The summary validator, quality gate, and whitespace check passed. The index and manifest match generation results, with the pre-existing manifest ordering preserved. The full Python suite had 169 passes and one failure in the repository-wide catalog test. The same baseline findings reproduce on the checkout’s unmodified commit because the existing *The King Is Dead: Second Edition* summary lacks required sections. [Repository validation](repository-validation.json)

[Canonical summary](../../../../../rules/I/inis.md) · [Final frozen snapshot](iteration-05/summary-snapshot.md) · [Final input fingerprints](iteration-05/input-manifest.json) · [Reader A](iteration-05/reader-a.json) · [Reader B](iteration-05/reader-b.json) · [Final grading and evidence](iteration-05/results.json) · [Model provenance](iteration-05/model-provenance.json)
