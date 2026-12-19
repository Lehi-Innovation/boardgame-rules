# Gloomhaven: Jaws of the Lion · Rules Eval

12 December 2026 · Bank version 2 · 285 scored questions · 37 unresolved questions outside the score.

## Scope and discovery

Cephalofair’s 2020 Learn to Play Guide (BGG 291457) covers the five tutorial scenarios and continuing campaign procedures, including solo, difficulty options and the alternative to using stickers. The supplied guide refers players to separate scenario books, the Rules Glossary, its Treasure Index and full decks. This test covers only the instructions and examples in the local guide. It leaves external content and genuine source gaps open.

The evaluator read the full extraction and checked the local PDF, including illustrations, card text, rotated panels and tables, before reading the existing summary body. The [reusable questions](../../../../rules-evals/gloomhaven-jaws-of-the-lion/questions.md), [key](../../../../rules-evals/gloomhaven-jaws-of-the-lion/key.md) and [map](../../../../rules-evals/gloomhaven-jaws-of-the-lion/coverage.md) started with no prior cases. Every discovery round paired a fresh source-only questioner with separate coverage review. The evaluator reconciled the proposals against the current bank and source, including further checks from reviewers and the map.

The [round table](bank-02/coverage.md) records additions, uncertainties and consecutive rounds with no additions. The [reviewers and counts](rounds.json) and [candidate decisions](discovery.json) cover 67 rounds, 2,532 proposals and 101 additional checks, including accepted cases from independent challenges. Every new scored or unresolved case reset the count.

The [first independent challenge](coverage-review-01.json) after round 41 reopened discovery. Its [resolution](coverage-resolution-01.json) added an empty-hand long rest and a Jump landing uncertainty, and clarified four draft answers. Round 42 added the empty-discard declaration question and clarified the two-card redraw before freeze. Rounds 43–45 then reviewed 80 proposals with no additions. A [new independent challenge](coverage-review-02.json) checked all 32 PDF pages, the complete extraction, bank and key and found no remaining material gaps.

## Method change

Run `2026-12-12-rules-evals-001` began on 12 December 2026 at 07:19 in Phoenix (UTC−07:00) under method 1. Bank 1 and iterations 1–2 retain those original inputs and results. The [iteration 2 audit](iteration-02/source-audit.json) identified the missing duration symbols and the Scenario 4 objective requirement. Those findings reopened discovery with Q251–Q252.

[Method 2](../../../../rules-evals/history.md) took effect on 12 December 2026 at 11:29:35 in Phoenix (UTC−07:00). Before freezing bank 2 I checked every PDF page for the [visual inventory](bank-02/coverage.md#visual-rules-and-examples), including the rotated stat groups and clipped labels in the PDF text. I reviewed the full bank for possible game states. The [wording record](premise-check.json) retains the original, correction and reason for each clarification, including which card versions are in play, attack timing and legal targets. Questions that deliberately test illegal actions remain.

The [third challenge](coverage-review-03.json) checked every prompt, the complete visual inventory and the PDF labels. It flagged a lethal opening hit with too many spare cards to be a later round. Its [resolution](coverage-resolution-03.json) corrects Q221 and separates two XP outcomes in Q139. I recorded a p. 11 diagram and caption mismatch and noted the cropped p. 23 example. The rulings stayed fixed and the consecutive count remained three.

Rounds 65–67 reviewed 62 proposals and added none. The [fresh challenge on the clarified bank](coverage-review-04.json) passed under method 2, including independent review of all 13 changed prompts, every scored and unresolved premise, all page groups and the visual inventory. Its six input hashes match the reviewed files. The level 0 boss immunity symbols remain unavailable (U37).

## Frozen test

The [first questions](questions.json), [key](answer-key.json), [map](coverage.md) and [manifest](input-manifest.json) remain available. The [expanded questions](bank-02/questions.json), [fixed key](bank-02/answer-key.json) and [manifest](bank-02/input-manifest.json) retain the original IDs and rulings, with [premise clarifications](premise-check.json) for the expanded test. Iteration 3 retested the exact bytes of iteration 2 before further repairs. Compare scores within each bank. Two fresh readers per iteration saw only identical copies of the questions and summary. Each answered the whole bank independently. They used the default inherited settings and no inherited history. Actual model and reasoning effort were unavailable for independent confirmation. Isolation used fresh contexts and instructions in the shared checkout.

Each grade uses the question ID to link the prompt, cited expected answer and original answer with supporting evidence. The evaluator compared every answer with the fixed key and checked summary support. All requested parts must be correct and supported. Missing or unsupported material is partial, including abstentions. A wrong ruling is incorrect.

| Iteration | Bank / size | Reader A correct / partial / incorrect | Reader B correct / partial / incorrect | Source audit | Evidence |
|---|---|---|---|---|---|
| 1 | 1 / 250 | 140 / 109 / 1 | 139 / 110 / 1 | — | [Snapshot](iteration-01/summary-snapshot.md) · [Questions](iteration-01/questions.json) · [Inputs](iteration-01/input-manifest.json) · [A](iteration-01/reader-a.json) · [B](iteration-01/reader-b.json) · [Grades](iteration-01/results.json) · [Settings](iteration-01/model-provenance.json) · [Checks](iteration-01/validation.json) |
| 2 | 1 / 250 | 250 / 0 / 0 | 248 / 2 / 0 | [MINOR](iteration-02/source-audit.json) | [Snapshot](iteration-02/summary-snapshot.md) · [Questions](iteration-02/questions.json) · [Inputs](iteration-02/input-manifest.json) · [A](iteration-02/reader-a.json) · [B](iteration-02/reader-b.json) · [Grades](iteration-02/results.json) · [Settings](iteration-02/model-provenance.json) · [Checks](iteration-02/validation.json) · [Changes](iteration-02/summary-changes.patch) |
| 3 | 2 / 285 | 259 / 26 / 0 | 259 / 26 / 0 | [Same text as 2](iteration-02/source-audit.json) | [Snapshot](iteration-03/summary-snapshot.md) · [Questions](iteration-03/questions.json) · [Inputs](iteration-03/input-manifest.json) · [A](iteration-03/reader-a.json) · [B](iteration-03/reader-b.json) · [Grades](iteration-03/results.json) · [Settings](iteration-03/model-provenance.json) · [Checks](iteration-03/validation.json) |
| 4 | 2 / 285 | 285 / 0 / 0 | 285 / 0 / 0 | [PASS](iteration-04/source-audit.json) | [Snapshot](iteration-04/summary-snapshot.md) · [Questions](iteration-04/questions.json) · [Inputs](iteration-04/input-manifest.json) · [A](iteration-04/reader-a.json) · [B](iteration-04/reader-b.json) · [Grades](iteration-04/results.json) · [Settings](iteration-04/model-provenance.json) · [Checks](iteration-04/validation.json) · [Changes](iteration-04/summary-changes.patch) |

## Findings and changes

The original summary often gave later campaign rules without an introduction point. Both readers were unsure when card losses could prevent damage, when coins and XP appeared, and whether a long rest could replace card play with an empty hand. A blanket restriction on elemental use led A to reject legal use of an earlier infusion. B omitted the one-time 25 gold award for each character after Scenario 2. Some answers missed available information, including the round in which newly revealed monsters act.

The first revision organizes setup and progression by scenario, explains sight and grants, separates selecting cards from resting, and distinguishes an existing element from an infusion due at turn end. It adds illustrated starts, monster and character statistics, ability and item examples, boss victory, full difficulty and XP tables, and the timing and recipients of campaign rewards. It also distinguishes the conflicting condition-token locations and health colors in the guide.

On iteration 2 reader B omitted the attacker adjacency of both red hexes in Close Cuts and where to find the character tokens. The independent auditor also found two missing instructions, now tested in Q251–252. The expanded baseline (iteration 3) used the same summary. Each reader left 24 of the new cases incomplete and missed two older details. Both missed the round of activation after a door opens. A also missed the triangle layout and B the token source. Both correctly interpreted the conflicting health colors. B correctly inferred that treasure alone permits an empty hex while flagging that the text only named money explicitly.

The next revision puts the missing objective requirement in Scenario 4 setup and decodes the duration symbols beside the active-card rules. It adds a guide to icons, attack areas, first-turn distances, alternate monster levels, the pictured perk choices and when an attack, grant or reveal takes effect. It explains the token source where the tokens are first used and gives the activation round beside the door rule. It directs readers to the physical boss card for the missing level 0 immunities.

## Verification

Each final reader scored 285/285 on the fixed version 2 regression set. This result applies to the tested questions and bytes. It gives no estimate for unseen questions. The independent audit covered the same [final text](iteration-04/summary-snapshot.md) against both source files and had no outstanding findings. The [checks](iteration-04/validation.json) include ID and hash reconciliation, byte identity with the [canonical summary](../../../../../rules/G/gloomhaven-jaws-of-the-lion.md), link checks, targeted structural validation and whitespace checks.

Verification fields and banner were preserved. The batch coordinator handles any later stamp, shared records, catalog updates and retesting if the file changes.

| Input | SHA-256 |
|---|---|
| gloomhaven-jaws-of-the-lion-rules.txt | `96a988a5480b8f692a8000c5d38d71455e00d856d634de4d8da31b03bcdbbe52` |
| gloomhaven-jaws-of-the-lion-rules.pdf | `5ece90b8054527a29ba56600d99a9b88c02fb567ee8334aac9bf9f70978f8fcb` |
| bank-02/questions.json | `1ab30a8da6fee6b08b6022692bbcc749e8e266a7b2876eacdc777c48f05e0376` |
| bank-02/answer-key.json | `89013321d13aea3be796406357d4477e5a74909cbe70d89b22cb7a1afbf993ce` |
| Summary 1 | `467aded24bd7271505a1a169c52ed1784e26de5e3aca97e82faa2d6625a2537c` |
| Summary 2 | `f0b7698194cc21d02784102dda29544faa2c4850a2e047df33d7e69d914b3b73` |
| Summary 3 | `f0b7698194cc21d02784102dda29544faa2c4850a2e047df33d7e69d914b3b73` |
| Summary 4 | `6af61f2fb42f80ccb6c62c934a129c80505f83d613e481f07e6f356f6548fae6` |
