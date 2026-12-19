# Harmonies · 2026-12-12-rules-evals-002

**Passed bank 1.** Both fresh readers scored 92/92 on the [final snapshot](iteration-03/summary-snapshot.md). Its [independent source audit](iteration-03/source-audit.json) passed with no findings. The [canonical summary](../../../../../rules/H/harmonies.md) matched those bytes at handoff.

## Scope and method

The run started 2026-12-12 at 11:27 in Phoenix (UTC−07:00) under [method 1](../../../../rules-evals/history.md). Method 2 took effect that day at 11:29:35 during discovery. Before any freeze, I added a [visual inventory](../../../../rules-evals/harmonies/coverage.md) and checked the feasibility of the scenarios. Two independent challengers checked the full bank and inventory. For example, with 120 tokens and 15 on display, refill 36 fails on player four’s turn in a four-player game. Q43 uses the space trigger for the mid-round example. The [ledger](coverage-ledger.json) preserves proposals, decisions and corrections.

The local English Game Rules with 2024 credits cover multiplayer (2–4), both board faces, Nature’s Spirits and Solo Mode. I read the complete extraction and all seven PDF sheets, including the missing chart values and icon details. Coverage ends with the printed examples and effects. The complete card faces, video and external supplements are outside these inputs. The rules verdict excludes catalog metadata such as the 30-minute estimate.

## Discovery

The bank started empty. During question design I viewed only the summary frontmatter. Twelve fresh questioners submitted 419 proposals, each checked by a distinct reviewer. The [first challenge](coverage-review-01.json) reopened discovery for stacking supports. The [changes](coverage-changes.patch) also clarify Q49, Q64, U03 and U06. The [second challenge](coverage-review-02.json) found no further gaps in all 102 cases.

| Round | Candidates | Scored additions | Unresolved additions | Zero streak |
|---|---:|---:|---:|---:|
| 1 | 88 | 84 | 8 | 0 |
| 2 | 44 | 2 | 1 | 0 |
| 3 | 43 | 3 | 1 | 0 |
| 4, 5, 6 | 24, 33, 47 | 0, 0, 0 | 0, 0, 0 | 1, 2, 3 |
| Challenge 1 | 99 cases reviewed | 1 | 0 | 0 |
| 7 | 20 | 1 | 0 | 0 |
| 8 | 25 | 0 | 0 | 1 |
| 9 | 25 | 1 | 0 | 0 |
| 10, 11, 12 | 23, 25, 22 | 0, 0, 0 | 0, 0, 0 | 1, 2, 3 |
| Challenge 2 | 102 cases reviewed | 0 | 0 | 3 |

The [ten unscored cases](unresolved.json) cover reflection, River endpoints, card and cube shortages, interrupted solo upkeep, setup disputes, the order of first-turn Spirit selection and unlisted sun scores. The printed book leaves these open. The result measures the fixed [questions](questions.json) and [key](answer-key.json) for this edition.

## Reader results

Counts give correct / partial / incorrect. Complete supported rulings pass. A material contradiction is incorrect. Omissions or unsupported claims without contradiction are partial. I checked every answer and its evidence against the key. Grade rows link to the prompt, requirement with citation and observed answer by zero-based JSON pointer.

| Iteration and grades | Reader A | Reader B | Source audit |
|---|---|---|---|
| [01 · baseline](iteration-01/results.json) | [44 / 46 / 2](iteration-01/reader-a.json) | [48 / 42 / 2](iteration-01/reader-b.json) | Not run |
| [02 · repairs](iteration-02/results.json) | [92 / 0 / 0](iteration-02/reader-a.json) | [90 / 2 / 0](iteration-02/reader-b.json) | [PASS](iteration-02/source-audit.json) |
| [03 · final](iteration-03/results.json) | [92 / 0 / 0](iteration-03/reader-a.json) | [92 / 0 / 0](iteration-03/reader-b.json) | [PASS](iteration-03/source-audit.json) |

Both original readers repeated the incorrect six-point awards for tall Trees and qualifying Mountains. The [main repair](iteration-02/summary-changes.patch) restores seven, the shortest River path and full scale, Island scoring, top colors, placement timing, examples, Spirit strips and solo rules. Some abstentions reflected cautious reading, such as A on same-turn stacking. On iteration 02, B omitted turn-end timing in Q76–77. The [last change](iteration-03/summary-changes.patch) states it explicitly for both solo card options.

The [baseline manifest](input-manifest.json) records the original summary hash. Each iteration keeps its own inputs, hashes, original answers and [model provenance](iteration-03/model-provenance.json). All six readers used fresh contexts without inherited history and were instructed to access only the snapshot and questions. Model and effort used inherited defaults. Independent runtime confirmation was unavailable.

[Final checks](iteration-03/validation.json) include the hashes, ID and pointer checks, targeted rules validation and scoped whitespace check. The [audited bytes](iteration-03/input-manifest.json) have SHA-256 `1efb231df063f2cfdaaa5506048ebfb3a4ae6973f8471d24ae4ef942d53ca4aa`. Verification fields, banner and shared files were left to the coordinator. A byte change after handoff requires another exact-snapshot test.
