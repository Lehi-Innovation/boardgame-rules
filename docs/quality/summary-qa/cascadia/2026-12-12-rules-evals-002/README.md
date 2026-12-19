# Cascadia • Rules Eval

Run `2026-12-12-rules-evals-002` began 2026-12-12 12:23:57 UTC−07:00 in Phoenix. **Method 2** took effect 2026-12-12 11:29:35 UTC−07:00. **Bank v1** is this edition's first regression set.

**Edition and scope.** The 16-page English AEG ©2021 book has no more specific printing identifier. The local PDF and [extraction](../../../../../extracted/cascadia-rules.txt) cover multiplayer, solo, Family, Intermediate, all pictured wildlife cards, the hiking chart, 15 scenarios, 25 Normal Game achievements and ten Rule Restrictions. The source includes setup and solo instructions. No separate setup, campaign or automated-opponent material, expansions or outside rulings were used. The actual Intermediate card is needed for its numerical scale. Of those two introductory tables, only Family appears in the booklet. The [coverage map](../../../../rules-evals/cascadia/coverage.md) separates the remaining uncertainties from the score, including incomplete variant instructions and conflicts in examples.

## Discovery

The source, including the PDF art, was reviewed before the summary body. Only frontmatter was inspected for identification. The bank started empty. Fresh questioners saw only the source and round focus. Distinct reviewers checked all candidates against the growing questions, key, coverage map and local source. Each addition reset the streak. The [ledger](coverage-ledger.json) gives the original candidates and dispositions. The [reusable questions](../../../../rules-evals/cascadia/questions.md) and [key](../../../../rules-evals/cascadia/key.md) align with the [frozen questions](questions.json) and [grading key](answer-key.json).

The [first challenge](coverage-review-01.json) after round 13 added Hawk D endpoint eligibility (Q137) and pair priority (U34), and clarified the first two Fox C answers in Q65. That reopened discovery. Round 24 was interrupted before a batch existed. A fresh replacement questioner and independent reviewer completed it once after resumption. Rounds 22–24 checked 15, 35 and 16 candidates respectively without additions.

The [second challenge](coverage-review-02.json) after round 24 added the two opening guarantees Q141–Q142. The proposed answer for Q141 needed one correction. The p3 mountain starter repeats the bear on its **two**-icon space. Each other starter repeats its marked species on a three-icon space. The ledger preserves the proposals and corrections before freezing.

The [third challenge](coverage-review-03.json) cleared all 143 scored cases and 38 open cases, including printed tables, diagrams, examples and scenario feasibility. It distinguished deliberate legality tests from accidental impossibilities and found none of the latter. It checked component limits and visible faces. The book does not show the face of every ordinary tile. The Hawk C arrows support a question about the picture, leaving the general minimum distance open. The example on p. 9 supplies usable totals even though Lee's animal counts would exceed 20.

The [round table](../../../../rules-evals/cascadia/coverage.md#discovery) records each addition and reset. Across 31 rounds, 865 proposals plus 35 reviewer or mapping decisions and five challenge decisions yield 905 ledger rows. After challenge 2, rounds 25–26 added nothing, 27 added two open cases and 28 added Q143. Rounds 29–31 checked 18, 20 and 25 proposals and added zero each. **Final streak 3.** The 38 [open cases](../../../../rules-evals/cascadia/coverage.md#source-limitations-outside-the-score) stay outside the score.

## Results

Each triple gives **correct / partial / incorrect** out of 143. Rows link the frozen inputs, original responses and independent checks. Every grade points to the actual prompt, fixed answer with source, and reader response using zero-based JSON pointers.

| Iteration | A | B | Evidence | Source audit |
| --- | ---: | ---: | --- | --- |
| [01 grades](iteration-01/results.json) | [29 / 112 / 2](iteration-01/reader-a.json) | [30 / 112 / 1](iteration-01/reader-b.json) | [manifest](iteration-01/input-manifest.json) · [text](iteration-01/summary-snapshot.md) · [provenance](iteration-01/model-provenance.json) · [validation](iteration-01/validation.json) | Baseline |
| [02 grades](iteration-02/results.json) | [142 / 1 / 0](iteration-02/reader-a.json) | [142 / 1 / 0](iteration-02/reader-b.json) | [manifest](iteration-02/input-manifest.json) · [text](iteration-02/summary-snapshot.md) · [provenance](iteration-02/model-provenance.json) · [validation](iteration-02/validation.json) · [patch](iteration-02/summary-changes.patch) | [PASS](iteration-02/source-audit.json) |
| [03 grades](iteration-03/results.json) | [143 / 0 / 0](iteration-03/reader-a.json) | [143 / 0 / 0](iteration-03/reader-b.json) | [manifest](iteration-03/input-manifest.json) · [text](iteration-03/summary-snapshot.md) · [provenance](iteration-03/model-provenance.json) · [validation](iteration-03/validation.json) · [patch](iteration-03/summary-changes.patch) | [PASS](iteration-03/source-audit.json) |
| [04 grades](iteration-04/results.json) | [143 / 0 / 0](iteration-04/reader-a.json) | [143 / 0 / 0](iteration-04/reader-b.json) | [manifest](iteration-04/input-manifest.json) · [text](iteration-04/summary-snapshot.md) · [provenance](iteration-04/model-provenance.json) · [validation](iteration-04/validation.json) · [patch](iteration-04/summary-changes.patch) | [PASS](iteration-04/source-audit.json) |

Both original readers required tile-first play on Q19. Reader A also asserted that order on Q121. Reader B described the listed order but withheld judgment on the restriction. The missing card values and achievements account for many abstentions. Q30 B correctly counted the one starter hex already specified in the question. Q30 A made that result conditional. Both Q108 answers ruled out using an opponent’s space or relocating an animal despite noting the lack of an express prohibition. Grading used the [original manifest](input-manifest.json) and unchanged key throughout.

Iteration 02 corrected placement order, free and paid refresh limits, destinations, refill and ending details. It describes the starter faces, all 20 wildlife cards, corridor and tie scoring, solo removal and ratings, Family rules and the achievement tables. Source limits remain explicit.

The only remaining omission in iteration 02 was Q78 for both readers. They correctly limited play to one achievement mode, but left Rule Restrictions out of the choices. All three names appeared in separate headings. Iteration 03 puts the mode list beside the choice and groups the scoring cards with scenario selection and the fixed-tile rule with orientation.

A [fresh adjudicator](adjudication-01.json) reviewed 19 borderline IDs across all six responses in iterations 01–03 without seeing the provisional grades. The [decision record](grade-review.json) preserves every changed grade and the initial totals. For example, Q08 requires where to set up the display. Q123 asks only about turning the new tile. General placement restrictions are additional context and no answer proposed moving an earlier tile. I retained the incorrect Q121 grade for the first A reader because it made an affirmative claim about normal placement order as well as abstaining on restriction 9. No prompt, key, support label or response changed.

## Verification

Two fresh readers per iteration received just the same snapshot and question file in separate contexts without inherited messages. Access was limited by instruction. All used the inherited default model and effort request. The runtime did not expose the actual model or effort for independent confirmation. A separate fresh auditor reviewed the final snapshot against the local sources without questions, answers or grades.

**PASS on bank v1.** Both readers scored 143/143 and the independent source audit passed the same [summary](../../../../../rules/C/cascadia.md). Its SHA-256 was `92137842c80a659d1a4977375164aa5a7fc5f4219ea5cfcfbac4fea75b0752d1`. This is a fixed regression result for this booklet. It does not establish exhaustive coverage.

Checked all prompt, key, response and grade IDs, pointer targets, ledger totals, input hashes, patch replay and report links. Targeted rules validation and whitespace checks passed. The coordinator updated the verification fields and banner after iteration 03. The [stamp changes](iteration-04/summary-changes.patch) affect only lines 11, 12 and 15. Iteration 04 repeated the full blind test and independent audit on those exact bytes. The rules body, question file and answer key were byte-identical to iteration 03. All earlier evidence files remain intact.
