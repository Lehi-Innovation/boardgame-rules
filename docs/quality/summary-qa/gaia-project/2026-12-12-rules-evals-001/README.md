# Gaia Project · Rules Eval · 2026-12-12

The [summary](../../../../../rules/G/gaia-project.md) covers the 2017 English base rulebook (24 pages), including the printed solo details, first-game maps, advanced options and all 14 factions. The separate Automa book, full physical boards, expansions and external rulings were outside the local sources. See [source review](source-review.json) and [SHA-256 inputs](input-manifest.json).

## Discovery and freeze

No inherited cases. The source map supplied 95 questions and 5 uncertainties before candidate comparison. Only the summary frontmatter was consulted during discovery. In 23 rounds, 23 fresh questioners and 23 distinct reviewers checked 1,080 proposals. The [coverage map and round table](../../../../rules-evals/gaia-project/coverage.md) links every decision and addition. The [first independent challenge](discovery/challenge-01.json) reopened discovery for the Xenos illustration conflict, U22. Rounds 21–23 added nothing and a [second independent challenge](discovery/challenge-02.json) found no meaningful gaps.

Frozen **gp-2017-en-v1** has [165 scored questions](questions.json) and a [fixed, page-cited key](answer-key.json). All 26 unresolved cases are listed separately in the coverage map, including uncertain shared-planet fees, token shortages, timing conflicts and limits of the pictured boards. No scored exclusions or key changes.

## Results

Reader columns give **correct / partial / incorrect** out of 165. The grade files link each ID by JSON pointer to its exact question, expected answer with source pages and observed answer with evidence.

| Frozen iteration | Reader A | Reader B | Checks |
|---|---:|---:|---|
| [01](iteration-01/summary-snapshot.md) · [inputs](iteration-01/input-manifest.json) · [grades](iteration-01/results.json) | [24 / 140 / 1](iteration-01/reader-a.json) | [23 / 139 / 3](iteration-01/reader-b.json) | [Validation](iteration-01/validation.json) |
| [02](iteration-02/summary-snapshot.md) · [inputs](iteration-02/input-manifest.json) · [grades](iteration-02/results.json) | [163 / 2 / 0](iteration-02/reader-a.json) | [163 / 2 / 0](iteration-02/reader-b.json) | [Validation](iteration-02/validation.json) · [changes](iteration-02/summary-changes.patch) · [audit PASS](iteration-02/source-audit.json) |
| [03](iteration-03/summary-snapshot.md) · [inputs](iteration-03/input-manifest.json) · [grades](iteration-03/results.json) | [165 / 0 / 0](iteration-03/reader-a.json) | [165 / 0 / 0](iteration-03/reader-b.json) | [Validation](iteration-03/validation.json) · [changes](iteration-03/summary-changes.patch) · [audit PASS](iteration-03/source-audit.json) |

The original summary omitted opening positions, detailed payments, technology effects, scoring and many faction exceptions. Both readers applied Clean-Up in round six. Reader B also redirected ordinary Itars discards to Gaia. The first revision restored those procedures, action and reward tables, power timing and exclusions. It flags the conflicts over the Xenos diagram and passing caption.

In iteration 02 both readers left out boxing spare advanced technologies in Q019 and the wait for the next Gaia phase in Q030. These were reader omissions. Both rules appeared elsewhere in their answers and the text. Iteration 03 places those details at the point of use and clarifies the gray federation token and colored payment spaces.

## Verification

Every pair used new contexts with fork_turns set to none, the same two frozen inputs and matching instructions except for output path. The [reader provenance](iteration-03/model-provenance.json) in each iteration records the requested inherited defaults. Exact runtime model and reasoning effort could not be independently confirmed. Isolation used task instructions within a shared checkout. Source auditors received the snapshot and local source only.

Final SHA-256 **7d8a2b80cb1de8ff02e23864171175d354c9072a48251e8cd32abe7b2fa84dcd**. Both readers passed this fixed regression bank. The independent audit covers those exact bytes. Input hashes, 165 unique answers and grades per reader, grade references, report links, targeted validation and scoped git diff checks passed. This result covers the stated benchmark and edition. It cannot establish exhaustive coverage.

The verification fields and banner are unchanged. Shared tracking and any stamping belong to the coordinator. A change to the tested bytes requires another exact-text check. See [run status](status.json).
