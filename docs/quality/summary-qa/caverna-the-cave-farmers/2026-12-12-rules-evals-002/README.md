# Caverna • Rules Eval and repair

**Both final readers scored 208/208.** The independent source audit passed the same bytes. This is a regression result on a known question set. It does not establish exhaustive coverage or predict results on unseen questions.

## Scope and method

- Run `2026-12-12-rules-evals-002` started 2026-12-12T12:28:49-07:00. Local dates use Phoenix time. Method 2 took effect 2026-12-12 11:29:35 UTC−07:00.
- English base rulebook, 24 pages, no printing number. Full and Introductory games, 1–7 players, the two-player changes, optional surprise reveal and built-in solo game. Setup is in this book. The supplied PDF omits the separate eight-page appendix listed on p.1. No expansion, campaign or Automa supplement was supplied.
- I checked the whole [extraction](../../../../../extracted/caverna-the-cave-farmers-rules.txt) and all pages of `source_pdfs/caverna-the-cave-farmers-rules.pdf`, including enlarged card art, before reading the summary body. Only the header was used to identify the game. [Visual inventory and source limits](../../../../rules-evals/caverna-the-cave-farmers/coverage.md) include the conflicting Sustenance and Ruby mining instructions. No outside rulings.
- Bank 1 started empty. The [questions](../../../../rules-evals/caverna-the-cave-farmers/questions.md) and [key](../../../../rules-evals/caverna-the-cave-farmers/key.md) now contain 208 scored cases. 24 unresolved cases stay outside both scores. The [ledger](coverage-ledger.json) records 952 proposals and 44 additional checks with decisions, references and reasons. A fresh source-only questioner and a distinct reviewer worked through every batch. The independent challenges checked all premises against legal play and checked the coverage of diagrams, tables and examples.

## Discovery

[Challenge 1](coverage-review-01.json) • [Challenge 2](coverage-review-02.json)

Round 17 resumed after an interruption. Both independent agents had completed and all 22 decisions were checked before counting it. After the first three consecutive rounds without additions, Challenge 1 identified Q205–207 covering the board boundary, initial cave contact and the visible four-player fee. Round 24 then added Q208 on both water locations. Rounds 25–27 found no additions.

Challenge 2 checked all 208 questions and rulings plus the 24 limitations and found no new gaps or accidental impossibilities. No corrections were needed. The final streak is three. Each challenge reviewed the whole bank. The table counts proposals from questioners separately from additional findings, so the challenges have no new questioner batch.

| Round | Focus | Proposals | Added scored | Added unresolved | Streak |
|---|---|---:|---|---|---:|
| 1 | Full walkthrough, variants and illustrated rulings | 154 | 167 (Q01–Q167) | 16 (U01–U16) | 0 |
| 2 | Shortages, housing and feeding | 49 | 6 (Q168–Q173) | 0 | 0 |
| 3 | Final harvest, scoring and variant endings | 44 | 5 (Q174–Q178) | 2 (U17–U18) | 0 |
| 4 | Player counts, boards, placement and refill | 51 | 2 (Q179–Q180) | 0 | 0 |
| 5 | Landscape, upgrades and adjacency | 50 | 5 (Q181–Q185) | 0 | 0 |
| 6 | Expeditions, action order and loot | 50 | 5 (Q186–Q190) | 2 (U19–U20) | 0 |
| 7 | Furnishing, children and family limits | 35 | 2 (Q191–Q192) | 1 (U21) | 0 |
| 8 | Feeding, conversions and purchase limits | 34 | 5 (Q193–Q197) | 0 | 0 |
| 9 | Solo stages and two-player changes | 40 | 3 (Q198–Q200) | 0 | 0 |
| 10 | Crowded farms, Dogs and newborn housing | 35 | 1 (Q201) | 1 (U22) | 0 |
| 11 | Two-player turn and harvest walkthrough | 35 | 0 | 0 | 1 |
| 12 | High-count competition and Imitation | 34 | 0 | 1 (U23) | 0 |
| 13 | Scoring pad, conditional awards and ties | 20 | 1 (Q202) | 0 | 0 |
| 14 | First play at three and four, supplies and early actions | 35 | 0 | 0 | 1 |
| 15 | Blocked spaces, placement, initiative and copies | 25 | 0 | 0 | 2 |
| 16 | Peaceful farming and successive harvests | 33 | 1 (Q203) | 0 | 0 |
| 17 | Solo resource timing and round boundaries | 22 | 0 | 0 | 1 |
| 18 | Food shortages, newborns and harvest choices | 12 | 0 | 0 | 2 |
| 19 | Mine access, overlays and copied benefits | 28 | 0 | 1 (U24) | 0 |
| 20 | Initial supplies, decks and player-count boundaries | 25 | 1 (Q204) | 0 | 0 |
| 21 | Final harvest, scoring pad, terrain and bonuses | 24 | 0 | 0 | 1 |
| 22 | Solo masks, pile thresholds, payments and mixed goods | 21 | 0 | 0 | 2 |
| 23 | Two-player turn order, growth and harvest timing | 23 | 0 | 0 | 3 |
| Challenge 1 | Independent visual and premise review | 0 | 3 (Q205–Q207) | 0 | 0 |
| 24 | Home board geometry, starting spaces and terrain | 20 | 1 (Q208) | 0 | 0 |
| 25 | Four-player fees, copies, choices and initiative | 18 | 0 | 0 | 1 |
| 26 | Congested housing, Dogs and simultaneous births | 17 | 0 | 0 | 2 |
| 27 | Expedition tiers, loot, strength increases and caps | 18 | 0 | 0 | 3 |
| Challenge 2 | New independent visual and premise review | 0 | 0 | 0 | 3 |

## Blind tests

Fresh pairs used separate contexts with no inherited history. Instructions restricted each to the identical frozen summary and question copy, with one response file each. Readers could share the filesystem. No external browsing or communication was allowed. Each launch used the same inherited default model and reasoning effort. Actual per-reader runtime settings were unavailable for confirmation.

See the original [manifest](input-manifest.json), [question file](questions.json) and [fixed key](answer-key.json). Each iteration retains raw answers, settings, SHA-256 hashes and grades. The three counts per reader are **correct / partial / incorrect**. Row references are zero-based JSON pointers to the prompt, expected facts and original answer. I graded each ID and all requested parts against the key. Unsupported answers and abstentions earn at most partial credit. A material contradiction is incorrect.

| Iteration | A | B | Audit | Evidence |
|---|---|---|---|---|
| 01 | 29 / 176 / 3 | 28 / 177 / 3 | — | [Summary](iteration-01/summary-snapshot.md) · [Prompts](iteration-01/questions.json) · [A](iteration-01/reader-a.json) · [B](iteration-01/reader-b.json) · [Grades](iteration-01/results.json) · [Hashes](iteration-01/input-manifest.json) · [Settings](iteration-01/model-provenance.json) · [Checks](iteration-01/validation.json) |
| 02 | 208 / 0 / 0 | 207 / 1 / 0 | [PASS](iteration-02/source-audit.json) | [Summary](iteration-02/summary-snapshot.md) · [Prompts](iteration-02/questions.json) · [A](iteration-02/reader-a.json) · [B](iteration-02/reader-b.json) · [Grades](iteration-02/results.json) · [Hashes](iteration-02/input-manifest.json) · [Settings](iteration-02/model-provenance.json) · [Checks](iteration-02/validation.json) · [Changes](iteration-02/summary-changes.patch) |
| 03 | 208 / 0 / 0 | 208 / 0 / 0 | [PASS reused](iteration-03/source-audit.json) | [Summary](iteration-03/summary-snapshot.md) · [Prompts](iteration-03/questions.json) · [A](iteration-03/reader-a.json) · [B](iteration-03/reader-b.json) · [Grades](iteration-03/results.json) · [Hashes](iteration-03/input-manifest.json) · [Settings](iteration-03/model-provenance.json) · [Checks](iteration-03/validation.json) |
| 04 | 208 / 0 / 0 | 208 / 0 / 0 | [PASS](iteration-04/source-audit.json) | [Summary](iteration-04/summary-snapshot.md) · [Prompts](iteration-04/questions.json) · [A](iteration-04/reader-a.json) · [B](iteration-04/reader-b.json) · [Grades](iteration-04/results.json) · [Hashes](iteration-04/input-manifest.json) · [Settings](iteration-04/model-provenance.json) · [Checks](iteration-04/validation.json) · [Changes](iteration-04/summary-changes.patch) |

## Revisions and verification

The baseline left most action choices, diagram values and solo procedures unstated. On Q29, Q62 and Q97 both readers repeated a return-to-supply rule for unhoused animals that omitted a player's immediate Work conversion. Q42 exposed conflicting instructions for feeding a newborn at a later first harvest. The revision restores those timing rules, distinguishes territory and capacity, and adds the board and deck layouts, arrows, copies, terrain, family actions, mines, farming, loot, score pad, room effects and solo schedule from this book. Section tables also separate illustrated icons from conflicting text. The first iteration's results retain each omission, abstention or contradiction, including overly cautious answers where the original treatment was incomplete.

Iteration 02 passed an independent source audit. Reader B's Q187 said the player could “build for 3 Ore”. That could describe either a cost or a reward. The move earns 3 Ore. I graded the ambiguity partial under that ID despite the supported label. The Mines section already specified a gain, so iteration 03 is a fresh pair on identical bytes. The two snapshots share the same source audit. Its copy in iteration 03 records reuse.

In iteration 03 both readers explicitly gave the builder the 3 Ore, ruled out forging there and barred the unarmed expedition. Their answers passed every ID with summary support. I accepted equivalent rules references, including the normal Wood price in the cited section for the same-turn fencing question. No answer on a different ID was used to supply a missing ruling.

For iteration 04 the coordinator changed only the two verification fields and the banner. I reproduced the stamped file by applying the saved patch to iteration 03 and compared the result byte for byte. All 37 prior evidence and bank files matched their pre-stamp hashes. The original questions and key stayed frozen.

Two new readers each scored 208/208 on the stamped file. Reader B's Q83 gives the correct solo round and cites the correct section. Its line number is one too high, so I recorded the precise location in the grade and kept the original response intact. A new independent auditor saw only the stamped snapshot and local sources, checked all 24 pages and found no material issues. No gameplay changes were needed.

Final [summary](../../../../../rules/C/caverna-the-cave-farmers.md) SHA-256 `16bc5eb94e94a403f7de2deca1160039bbfc922cc0618ad3f0e0e1062d36a491`. The canonical file matched the final snapshot byte for byte at validation. Checked all source and benchmark hashes, response hashes, unique IDs, pointer targets, totals and round counts. The targeted rules validator and scoped whitespace checks passed. The coordinator supplied the verification fields and banner. Any later byte change requires a new test.
