# Pandemic Legacy: Season 1 · Rules Eval

**12 December 2026 · Bank v1.0 · 171 scored questions.** The [revised summary](../../../../../rules/P/pandemic-legacy-season-1.md) passed both independent readers and the source audit on the same bytes.

## Scope and discovery

I read the [local extraction](../../../../../extracted/pandemic-legacy-season-1-rules.txt) and inspected all nine pages of the supplied PDF (2015 English F2Z, printed pp. 2–16 plus cover) before reading the summary body. The test covers campaign and practice play, including the starting cards, stickers, diagrams, calendar and examples. It excludes sealed instructions and other editions. [Twenty open questions](unresolved.json) remain unscored, including warm-up Event counts and scar timing on the eighth outbreak.

Starting with zero cases, 24 fresh questioner and reviewer pairs checked 743 proposals. The [ledger](coverage-ledger.json) also records 50 additional checks. The [first independent review](coverage-review-01.json) reopened discovery after round 21, adding Q170, Q171 and U20. Rounds 22–24 checked 20, 42 and 25 proposals with zero additions. A [second independent review](coverage-review.json) found no meaningful gaps. Its four precision edits went into the key before testing.

See the [rule map](coverage.md), [additions by round](coverage.md#discovery), [reusable questions](../../../../rules-evals/pandemic-legacy-season-1/questions.md), [cited rulings](../../../../rules-evals/pandemic-legacy-season-1/key.md), [frozen questions](questions.json), [fixed key](answer-key.json) and [source and bank hashes](input-manifest.json).

## Results

Counts are **correct / partial / incorrect** out of 171. Each reader score links to the original response. Grades match the expected ruling and actual answer by ID. Every material part needed support. An abstention or ungrounded answer was partial and a contradictory ruling was incorrect.

| Snapshot | Reader A | Reader B | Evaluation | Audit | Evidence |
|---|---|---|---|---|---|
| [01](iteration-01/summary-snapshot.md) | [131 / 36 / 4](iteration-01/reader-a.json) | [131 / 36 / 4](iteration-01/reader-b.json) | [Grades](iteration-01/results.json) · Baseline | — | [Inputs](iteration-01/input-manifest.json) · [Runtime](iteration-01/model-provenance.json) · [Checks](iteration-01/validation.json) |
| [02](iteration-02/summary-snapshot.md) | [169 / 2 / 0](iteration-02/reader-a.json) | [169 / 2 / 0](iteration-02/reader-b.json) | [Grades](iteration-02/results.json) · [Changes](iteration-02/summary-changes.patch) | [PASS](iteration-02/source-audit.json) | [Inputs](iteration-02/input-manifest.json) · [Runtime](iteration-02/model-provenance.json) · [Checks](iteration-02/validation.json) |
| [03](iteration-03/summary-snapshot.md) | [171 / 0 / 0](iteration-03/reader-a.json) | [171 / 0 / 0](iteration-03/reader-b.json) | [Grades](iteration-03/results.json) · [Changes](iteration-03/summary-changes.patch) | [PASS](iteration-03/source-audit.json) | [Inputs](iteration-03/input-manifest.json) · [Runtime](iteration-03/model-provenance.json) · [Checks](iteration-03/validation.json) |

Both baseline readers treated funding as optional up to a cap and chose Events and characters before seeding. The explicit Funding rule on p. 4 requires the number to equal funding. Printed steps 4–7 put infections first. Two partial answers per reader also missed panic overlays despite the original general rule. Repairs restored setup and deal sizes, objective and rate tracks, map examples, Legacy handling, Civilian and sticker effects, and clarified hand, Event, outbreak and upgrade timing.

Iteration 2 passed source review. Both readers missed the end upgrades after a second loss. A omitted the Infection discard destination and B omitted the panic overlay in the station example. Iteration 3 groups both station stickers in one instruction, includes upgrades in every outcome row, and clarifies draw, Event and discard timing.

Two new readers per iteration used separate contexts without parent history on a shared filesystem. They received only the same snapshot and questions. All requested settings used inherited defaults. The runtime did not expose each reader's resolved model or reasoning effort for confirmation. The independent source auditor received the snapshot and local sources without questions, answers or grades.

**Final audit and checks.** The auditor returned PASS with no findings. The printed source does not verify the existing 60-minute estimate or external catalog metadata. The targeted validator and whitespace checks passed. [Validation](validation.json) covers IDs, scores, links, hashes, patches and byte equality with the canonical file at completion. Verification fields and banner are unchanged. The coordinator handles any stamping and subsequent byte checks.

Final SHA-256 is `cd0440b52182bd0fc19abbcabb00d44dcc9b7b1afe7398e570bfdba8affe3a90`. This result measures the fixed regression set. A new held-out test would require a separately frozen bank.
