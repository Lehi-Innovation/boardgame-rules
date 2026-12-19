# Great Western Trail · Rules Eval

**Passed** on December 12, 2026. Both readers scored 150/150 on the repaired summary. The final source audit passed.

Run `2026-12-12-rules-evals-002` began 2026-12-12 at 11:27 Phoenix (UTC−07:00). See [current status](status.json).

## Scope

The 2016 eggertspiele English base rules cover 2–4 players. The local rulebook (`source_pdfs/great-western-trail-rules.pdf`) includes setup, the later shuffled neutrals, randomized common building faces, A–G and all 20 private faces. The [extraction](../../../../../extracted/great-western-trail-rules.txt) drops symbols and separates some captions from images. The PDF supplies the rule-bearing diagrams. No separate setup sheet, expansion, later edition, solo or campaign source was supplied or assumed.

## Method

Started with method 1. [Method 2](../../../../rules-evals/history.md) took effect at 11:29:35 Phoenix on December 12 during discovery. The new checks address symbols lost in extraction and infeasible scenario assumptions. Before any freeze the evaluator checked all 16 pages against the extraction, indexed diagrams and worked examples in the [coverage map](../../../../rules-evals/great-western-trail/coverage.md) and recorded the source limitations there. The evaluator saw only the original summary's frontmatter during question selection.

Each discovery pass used a new source-only questioner and a different reviewer without inherited history. The [ledger](coverage-ledger.json) preserves each proposal and reconciled decision, including source-map checks and the ID for each open case. The first pass compared proposals with an empty inherited bank and same-round draft map cases. The original [questions](../../../../rules-evals/great-western-trail/questions.md) and [key](../../../../rules-evals/great-western-trail/key.md) are available in reusable form.

## Coverage challenge

The [first independent challenge](coverage-review-01.json) checked all 138 questions and 24 open cases after round 20. It verified scenario feasibility and found two distinct rulings in the artwork. One forward space from 4 reaches 6 (Q139). The fifth station combines a dark disc site and a master, with legible fourth and fifth values on page 16 (Q140). Cross-branch adjacency for 8b stays open as U025. A known prior upgrade bars a repeat under page 12 even after relocation (Q141). Only tracking that history remains open in U003. The review also clarified engineer slot numbering and a movement citation. These corrections and the four additions are recorded as C1 in the ledger. The streak reset at that point. Challenge hashes describe the draft reviewed before reconciliation.

The [second challenge](coverage-review-02.json) reviewed all 141 questions and 25 open cases after the next three complete rounds. The three negative-price teepee spaces lie off the trail (Q142). All five later stations have dark corners (Q143). The evaluator also reconciled freight crosses on pages 4, 9 and 16 (Q144). The combined hand-disc cost and freight threshold for disc relocation stays open in U026. The key now qualifies Q015 by path and the wording of Q047 explicitly asks about empty hazard sections. C2 reset the count again.

The round 28 reviewer stopped on a workspace credit error before writing decisions. At 16:50 Phoenix on December 12, the evaluator recovered the intact 19-question batch and assigned the entire comparison to a new independent reviewer, r28b. Only the complete review counted. The distinction between shipping to Kansas City at 9a and ending the trail there became Q150.

Rounds 29–31 added nothing. The [third independent review](coverage-review-03.json) checked all 150 scored cases, 26 open cases and all 16 pages. It found no missing ruling or infeasible scenario. Its coverage hash precedes appending the C3 row. The [discovery record](../../../../rules-evals/great-western-trail/coverage.md#discovery-record) reconciles all 900 proposals and 42 supplemental checks from an empty initial set, including all three challenge passes. The final three-round streak applies to this edition and scope.

## Blind benchmark

Version `2016-en-v1` uses [150 fixed questions](questions.json) and the [predefined key](answer-key.json). The [baseline manifest](input-manifest.json) and each iteration fingerprint the PDF, extraction, questions, key and exact summary bytes. The [26 open issues](../../../../rules-evals/great-western-trail/coverage.md#open-questions) are excluded from scoring. Each pair read only its snapshot and identical question copy in separate fresh contexts. Both inherited the default model and effort, with no overrides. Actual model and effort were unconfirmed. Isolation was by instructions and fresh context.

The grader compared every response to its own ID, counting an omission or unsupported claim as partial and a material contradiction as incorrect. Grade columns point to the exact question, expected facts with citations, and original answer with support label and evidence. Reader self-assessments did not determine grades.

## Repair

Both baseline readers got 67 of 150 complete. The baseline placed the $3 at track 39 after the opportunity to upgrade the return station. Page 12 awards it before that decision. Pages 5, 6 and 9 also distinguish the immediate movement-disc cash from the separate 3 VP disc. The repair corrected both sequences and the objective discard on 1b. It added the missing player-count, cattle, worker, master, private building, city and transport details from the printed symbols and explained when to resolve an action, upgrade, payment, refill or final turn.

Some baseline gaps involved the reader's answer. At Q069 reader A omitted the immediate placement step. At Q105 the same reader supplied an unsupported $1, where the printed reward is $2. The original responses and grades remain in the table. The [revised rules](../../../../../rules/G/great-western-trail.md) preserve the original verification fields and banner for the coordinator.

Iteration 02 had three partial answers. Both readers omitted the opportunity to upgrade after backing onto a turnout (Q029). Reader A gave both hire prices without identifying the −2 symbol as the surcharge (Q030). The revised sections on backing up and neutral A give those facts. Iteration 03 repeated the blind test on unchanged bytes. Its audit record links to the [independent review of iteration 02](iteration-02/source-audit.json) and identifies reuse by hash. That review found no material errors or omissions on the 16 pages. The book does not establish play time or catalog ID.

Iteration 03 again missed the turnout decision and both readers calculated Q073 correctly while omitting the instruction to set the income apart. Page 8 uses that money to track the limit for delivery. For iteration 04 the evaluator grouped the reverse requirement with its station opportunity, labeled A's two hire symbols and split income into four steps. The question bank and key stayed fixed.

## Results

Both iteration 04 readers answered all 150 questions correctly, with no unsupported guesses. Scores below are **correct / partial / incorrect** for each reader. The [final independent audit](iteration-04/source-audit.json) compared all 16 pages with those exact bytes and returned PASS with no findings. The result covers this fixed regression set and edition. It cannot establish exhaustive coverage or model equivalence.

| Iteration | Reader A | Reader B | Audit | Evidence |
| --- | --- | --- | --- | --- |
| 01 | [67/80/3](iteration-01/reader-a.json) | [67/81/2](iteration-01/reader-b.json) | — | [frozen inputs](iteration-01/input-manifest.json) · [summary](iteration-01/summary-snapshot.md) · [questions](iteration-01/questions.json) · [settings](iteration-01/model-provenance.json) · [grades](iteration-01/results.json) · [validation](iteration-01/validation.json) |
| 02 | [148/2/0](iteration-02/reader-a.json) | [149/1/0](iteration-02/reader-b.json) | [PASS](iteration-02/source-audit.json) | [frozen inputs](iteration-02/input-manifest.json) · [summary](iteration-02/summary-snapshot.md) · [questions](iteration-02/questions.json) · [settings](iteration-02/model-provenance.json) · [grades](iteration-02/results.json) · [validation](iteration-02/validation.json) · [changes](iteration-02/summary-changes.patch) |
| 03 | [148/2/0](iteration-03/reader-a.json) | [148/2/0](iteration-03/reader-b.json) | [Reused PASS](iteration-03/source-audit.json) | [frozen inputs](iteration-03/input-manifest.json) · [summary](iteration-03/summary-snapshot.md) · [questions](iteration-03/questions.json) · [settings](iteration-03/model-provenance.json) · [grades](iteration-03/results.json) · [validation](iteration-03/validation.json) |
| 04 | [150/0/0](iteration-04/reader-a.json) | [150/0/0](iteration-04/reader-b.json) | [PASS](iteration-04/source-audit.json) | [frozen inputs](iteration-04/input-manifest.json) · [summary](iteration-04/summary-snapshot.md) · [questions](iteration-04/questions.json) · [settings](iteration-04/model-provenance.json) · [grades](iteration-04/results.json) · [validation](iteration-04/validation.json) · [changes](iteration-04/summary-changes.patch) |

## Verification

Final summary SHA-256 is `dd137eae13e030f1ac43f249d48cca9b2b87b6dbc3b0d6171597e344266ec563`. The canonical file matched the final snapshot and audit. All four iterations retained the original source, question and key hashes. All 1,200 answers were graded by ID. Checks verified unique and complete ID sets, grade pointers, response hashes, patches, links, the candidate ledger and the three-round streak. The [targeted validation](iteration-04/validation.json) and whitespace checks passed. Shared stamping and catalog updates remain with the coordinator. A stamp that changes the bytes would need another exact-text test.
