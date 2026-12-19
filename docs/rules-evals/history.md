# Rules Eval method history

**Current method 2** · [Workflow](README.md) · [Rolling queue](../quality/summary-qa/batches/2026-12-12-rules-evals-002/README.md)

Times are for Phoenix, UTC−07:00. A method version identifies the checks required for a run. A bank version identifies that game's frozen questions and answers. Passing a bank documents the tested rules and edition only.

## Changes

Add a dated entry for every workflow change. Include the observed problem, new check, first applicable runs, affected earlier versions and how to revisit them. Link to the evidence. Never replace an earlier result or infer a method from the completion date. A run that crosses a change keeps its starting method until it documents the additional checks. Record both versions if it adopts the change.

### 2026-12-12 13:17 · Queue closed to new games

The [rolling queue](../quality/summary-qa/batches/2026-12-12-rules-evals-002/README.md) closed with Great Western Trail, Frosthaven, Brass: Lancashire, Cascadia and Caverna still active. These five keep their reviewers, repairs and retests. No slots will be refilled. The coordinator instructions now distinguish closing the queue from interrupting a game. No earlier scores are affected.

### 2026-12-12 12:31 · Rolling limit reduced to three

Eight games were already underway. All can finish. The coordinator pauses new assignments until only two games remain active, then fills each opening up to three. The cap applies to game sessions. Each game keeps its independent reviewers and two blind readers. This scheduling change requires no retests.

### 2026-12-12 12:31 · Grading clarification under method 2

In [Concordia iteration 3](../quality/summary-qa/concordia/2026-12-12-rules-evals-002/iteration-03/reader-b.json), Reader B supplied every ID exactly once but swapped the answers for Q20 and Q21. The [grading guide](../quality/summary-qa/README.md#grade-every-requested-part) now illustrates how to apply the existing per-question rule. Preserve both grades and run a fresh pair when the mix-up is the reader's. This changes no score or requirement. Revisit only records that credited a response under a different ID.

### 2026-12-12 11:29:35 · Method 2

The [Jaws of the Lion audit](../quality/summary-qa/gloomhaven-jaws-of-the-lion/2026-12-12-rules-evals-001/iteration-02/source-audit.json) found two omissions after the original 250-question test, including bonus duration symbols lost in extraction. The [Gloomhaven challenge](../quality/summary-qa/gloomhaven/2026-12-12-rules-evals-001/coverage-review-02.json) caught a question that needed an explicit distance.

- Inventory rule-bearing artwork, tables and worked examples by source location and link their distinct decisions to question IDs. Document conflicts and unavailable material.
- Have the independent coverage reviewer check the inventory and whether each scenario can occur. Preserve deliberate questions about illegal actions. Record corrected assumptions before freezing.
- Apply both checks to new runs and invite the eight live runs to adopt them before their next freeze. Mark a transition only when the evidence supports it.
- **Revisit method 1** by checking the existing map and scenario premises first. The five completed games below are candidates for this check. Reuse the bank if the evidence already satisfies both checks. If a new case surfaces, restart the three-round count, repeat the independent challenge and version the bank. Any changed scored inputs require a new pair of readers. Recheck the source when the summary changes.

### 2026-12-12 11:27–11:30 · Scheduling and evidence

The queue grew from five simultaneous games to eight at 11:27. At 11:28 it switched to replacing each finished game immediately. Shared catalog changes remain sequential. New assignments use compact grade records linked to the original answers. None of these changes affects scoring or requires a retest. The [rolling tracker](../quality/summary-qa/batches/2026-12-12-rules-evals-002/README.md) keeps the original start time for the continuing game.

### 2026-12-12 07:12:42 · Method 1

Commit `e28c2c25` integrated independent question generation and review into the existing summary QA workflow. Discovery requires three consecutive substantive rounds with no new scored or unresolved cases. An independent challenge can reopen it. Two fresh readers must each answer every scored question correctly on the exact final summary and a separate source auditor must pass that text.

**Revisit earlier reports** by checking source scope and blockers first. Reuse valid questions, carry forward previous evidence and run discovery under the current method. A historical reader score alone cannot establish the later coverage requirements.

## Runs

### Method 1 completed before method 2

| Game and report | Completed locally | Both final readers | Revisit |
| --- | --- | --- | --- |
| [No Thanks!](../quality/summary-qa/no-thanks/2026-12-12/README.md) | 2026-12-12 07:18 | 52/52 | Check the available text and example premises. The evaluation used the extraction. |
| [Brass: Birmingham](../quality/summary-qa/brass-birmingham/2026-12-12-rules-evals-001/README.md) | 2026-12-12 08:42 | 94/94 | Check the market and income diagrams and double-rail examples. |
| [Pandemic Legacy: Season 1](../quality/summary-qa/pandemic-legacy-season-1/2026-12-12-rules-evals-001/README.md) | 2026-12-12 09:12 | 171/171 | Check illustrated starting cards, sticker effects and setup timing. |
| [Gaia Project](../quality/summary-qa/gaia-project/2026-12-12-rules-evals-001/README.md) | 2026-12-12 09:22 | 165/165 | Check map and faction prerequisites, including the Xenos diagram conflict. |
| [Gloomhaven](../quality/summary-qa/gloomhaven/2026-12-12-rules-evals-001/README.md) | 2026-12-12 11:21 | 287/287 | Check obscured item symbols, illustrated actions and positioning assumptions. |

### Rolling runs

The [per-game list](../quality/summary-qa/batches/2026-12-12-rules-evals-002/README.md) records method, start time, scores and evidence. Jaws of the Lion started in the [first group](../quality/summary-qa/batches/2026-12-12-rules-evals-001/README.md) and continued in the rolling queue with one set of files. Add links to later queue reports here. For a revisit, link the new run to its predecessor and record which changes it closes.

### Before method 1

These 23 game reports predate the three-round requirement. Run IDs identify their source directories. Some game reports describe unfinished work or a limited scope. Consult the linked evidence and subsequent coordinator notes before scheduling a recheck.

| Game and evidence | Run ID | Historical note |
| --- | --- | --- |
| [Ark Nova](../quality/summary-qa/ark-nova/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | See report |
| [Cosmic Encounter](../quality/summary-qa/cosmic-encounter/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | Incomplete at checkpoint |
| [Dead Last](../quality/summary-qa/dead-last/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | See report |
| [Dune: Imperium](../quality/summary-qa/dune-imperium/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | See report |
| [Dune: Imperium – Uprising](../quality/summary-qa/dune-imperium-uprising/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | See report |
| [El Grande](../quality/summary-qa/el-grande/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | Awaiting source |
| [Heat: Pedal to the Metal](../quality/summary-qa/heat-pedal-to-the-metal/2026-11-04/README.md) | 2026-11-04 | Pilot and expansion |
| [Inis](../quality/summary-qa/inis/2026-12-02/README.md) | 2026-12-02 | See report |
| [John Company: Second Edition](../quality/summary-qa/john-company-second-edition/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | See report |
| [Lords of Vegas](../quality/summary-qa/lords-of-vegas/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | See report |
| [Nemesis](../quality/summary-qa/nemesis/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | Awaiting source |
| [New Angeles](../quality/summary-qa/new-angeles/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | Incomplete at checkpoint |
| [Oath: Chronicles of Empire and Exile](../quality/summary-qa/oath-chronicles-of-empire-and-exile/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | See report |
| [Obsession](../quality/summary-qa/obsession/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | See report |
| [Orleans](../quality/summary-qa/orl-ans/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | See report |
| [Pandemic](../quality/summary-qa/pandemic/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | See report |
| [Root](../quality/summary-qa/root/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | See report |
| [Scythe](../quality/summary-qa/scythe/2026-11-04-batch-231507/README.md) | 2026-11-04-batch-231507 | See report |
| [Sidereal Confluence: Trading and Negotiation in the Elysian Quadrant](../quality/summary-qa/sidereal-confluence/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | See report |
| [So Clover!](../quality/summary-qa/so-clover/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | Pending integration in game report |
| [Spirit Island](../quality/summary-qa/spirit-island/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | Stopped at checkpoint |
| [Splendor](../quality/summary-qa/splendor/2026-11-04/README.md) | 2026-11-04 | Pilot and expansion |
| [Unmatched: Battle of Legends, Volume One](../quality/summary-qa/unmatched/2026-11-05-batch-002957/README.md) | 2026-11-05-batch-002957 | See report |
