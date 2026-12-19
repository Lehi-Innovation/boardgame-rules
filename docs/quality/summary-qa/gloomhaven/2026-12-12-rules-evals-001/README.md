# Gloomhaven · Rules Eval · 2026-12-12

Version `2026-12-12-rules-evals-001.v1` tests the [summary](../../../../../rules/G/gloomhaven.md) against the local English **Second Printing** (p52). The 52-page rulebook covers the base game, campaign and casual play, illustrated examples, solo and open information, reduced randomness, permanent death and random dungeons. The PDF resolves diagrams, icons, table alignment and small print missing from the extraction. No external rulings, other printings, expansions or unprinted scenario or card details were used.

## Coverage

The source map began with 0 inherited questions, 127 new cases and 4 uncertainties. Only the summary frontmatter was visible during selection. 45 fresh questioner and reviewer pairs checked 1,732 proposals. The ledger also tracks 66 reviewer findings and 12 mapping decisions. The [coverage map](../../../../rules-evals/gloomhaven/coverage.md) lists additions by round and the 22 unresolved questions excluded from scoring. The [decision ledger](discovery.json) preserves proposals, matches, reasons, additions and review decisions.

The [first challenge](coverage-review-01.json) reopened discovery after round 42, adding Q278–287 and U021–022 and clarifying the key. The [second](coverage-review-02.json) found no new cases. We specified adjacency for ordinary Retaliate on Q242 and clarified visibility and elemental decay. The [final challenge](coverage-review-03.json) found no gaps or key errors. Its coverage hash predates the entry for its own review. The final 3 rounds added nothing. This establishes coverage for the tested scope only.

The reusable [questions](../../../../rules-evals/gloomhaven/questions.md) and [key](../../../../rules-evals/gloomhaven/key.md) were settled before reading the summary body. The [frozen prompts](questions.json), [fixed answers and citations](answer-key.json) and [input hashes](input-manifest.json) apply to all iterations.

## Complete answers out of 287

Each cell gives correct / partial / incorrect counts. A pass requires every requested part with support in the snapshot. Abstentions count as partial. Material contradictions count as incorrect. Each iteration retains the original responses with evidence, grades linked by ID, input hashes, runtime provenance and validation.

| Iteration | Reader A | Reader B | Evidence |
| --- | --- | --- | --- |
| 1 | [ 81 / 203 / 3 ](iteration-01/reader-a.json) | [ 82 / 202 / 3 ](iteration-01/reader-b.json) | [Snapshot](iteration-01/summary-snapshot.md) · [grades](iteration-01/results.json) · [settings](iteration-01/model-provenance.json) · [checks](iteration-01/validation.json) |
| 2 | [ 284 / 3 / 0 ](iteration-02/reader-a.json) | [ 283 / 4 / 0 ](iteration-02/reader-b.json) | [Snapshot](iteration-02/summary-snapshot.md) · [grades](iteration-02/results.json) · [settings](iteration-02/model-provenance.json) · [checks](iteration-02/validation.json) · [changes](iteration-02/summary-changes.patch) · [audit](iteration-02/source-audit.json) |
| 3 | [ 287 / 0 / 0 ](iteration-03/reader-a.json) | [ 287 / 0 / 0 ](iteration-03/reader-b.json) | [Snapshot](iteration-03/summary-snapshot.md) · [grades](iteration-03/results.json) · [settings](iteration-03/model-provenance.json) · [checks](iteration-03/validation.json) · [changes](iteration-03/summary-changes.patch) · [audit](iteration-03/source-audit.json) |

Each reader had a fresh context and instructions to read only the same snapshot and question file. Each pair used inherited defaults and identical instructions except the destination. Task names were available. Actual runtime model and reasoning effort were unconfirmed.

## Findings and verification

**Baseline.** Both readers put monster setup after the introduction (Q004), extended immunity beyond negative conditions (Q087) and barred armor during an enemy turn while stunned (Q201). Most other misses involved absent or incomplete rules, tables and illustrated examples. A’s unsupported identification of the recovery symbol (Q161) earned partial credit. A’s caveats on Q051 and Q222 left all requested facts supported, so those answers earned full credit.

**First repair.** Reorganized setup and turns, restored illustrated stats and effects from the PDF and expanded movement, attacks, monster decisions, campaign costs, rewards, end conditions and variants. In iteration 2, B omitted personal setup supplies (Q002). Both missed finishing the round on exhaustion (Q067), opening the quest reward (Q112) and the deadline for using reactive armor (Q201).

**Second repair.** Grouped supplies and made those three timing and reward rules explicit where used. Independent auditor `audit02` also found a minor omission. The p2 PDF layers confirm the partly hidden Body slot and four temporary −1 cards on Swordedge Armor. Added both to the example. These apply the existing equipment and mandatory-use rules in Q007, Q009 and Q279 without a distinct new decision.

**Final check.** Both fresh readers answered all 287 cases completely from iteration 3. Independent auditor `audit03` compared that snapshot to the full extraction and PDF without the bank or reader results and returned PASS with no findings. The 22 source uncertainties remain unscored, including conflicting end triggers and the absent level 8 solo monster setup.

[Validation](validation.json) checks the frozen hashes, IDs, grade correspondence and links, runs the targeted rules validator and checks summary diff whitespace. Final tested SHA-256 is `b595bd21ef0f1ec1dbaf25a60f6459b4206e02358c8a190e54c0b4c7ac20f622`. The source audit and scores apply to these bytes and this fixed regression set. Verification fields, banner and shared catalog work remain with the coordinator. Any later stamp that changes these bytes requires another exact-text check.
