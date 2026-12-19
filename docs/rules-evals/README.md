# Rules Eval

A **Rules Eval** tests whether a player can get accurate answers from a game's rules summary alone. First, two agents build and challenge a comprehensive question set. Then two independent readers test the same frozen set. Use the misses to improve the summary and test again. This is the discovery stage of [Rules Summary Question Answering](../quality/summary-qa/README.md).

## Run one

| Goal | Codex | Claude Code |
| --- | --- | --- |
| Evaluate, fix and retest | `$rules-eval no-thanks` | `/rules-eval no-thanks` |
| Report without changing files | `$rules-eval no-thanks --check-only` | `/rules-eval no-thanks --check-only` |

Replace `no-thanks` with a game name or slug. To run manually, follow the same steps below. In `--check-only` mode, run the full discovery process and baseline with all changes held in memory.

## Track the method

Check the [method history](history.md) at dispatch. Record the method version, source edition, run ID and start time with UTC offset. The method version describes how we test. The question bank version identifies which questions we test. Keep both in the report. For multiple games, the coordinator owns the [run list](history.md#runs) and the [rolling queue](../quality/summary-qa/multi-game-prompt.md).

When a run exposes a repeatable weakness, update the relevant instructions and log the effective time, trigger, change, affected runs and smallest useful recheck. Give changes to coverage, grading or required evidence a new method version. Log scheduling and editorial changes without requiring retests. Keep the previous result and version. Record a mid-run change only after checking the new requirements and linking the evidence. Record read-only evaluations in the response.

## 1. Map the rulebook

Match `rules/<letter>/<slug>.md` (use `0-9` for numeric titles) to the correct game and edition using its frontmatter. Read the corresponding `extracted/<slug>-rules.txt` or the original PDF in `source_pdfs/`. Check the PDF when a table, diagram or extraction is unclear. If neither source establishes a ruling, record it as unresolved and leave it out of the scored set.

Work from the source before reading the summary body. List each rules section and its distinct decisions, exceptions and interactions. Include tables, examples, diagrams, player counts, variants and any expansions in scope. Reuse the latest question bank and key for this edition from `docs/quality/summary-qa/<slug>/` or `docs/rules-evals/<slug>/`. Recheck inherited cases against the source. Start with an empty list only for a new game.

- [questions.md](no-thanks/questions.md) contains stable IDs such as `Q01` and just the player questions. Avoid hints and section names.
- [key.md](no-thanks/key.md) identifies the edition and source. For each ID, record the required facts or calculation and a rulebook page or section with line numbers.
- [coverage.md](no-thanks/coverage.md) maps each rule and exception to question IDs, tracks unresolved questions (`U01`, etc.) with reasons, and records the discovery rounds. Flag holes for the next round.

**Check visual rules.** Inventory rule-bearing diagrams, examples, cards, icons and tables by page or section in the coverage map. Group repeated artwork. Check the original when extraction drops information. Link each distinct decision to a scored or unresolved ID. Record why an illustration adds no decision, or identify a missing or unreadable source. A picture and its caption can disagree. Document the conflict without inventing a resolution.

## 2. Discover questions until three consecutive rounds find nothing new

Start the count at zero for every run, even when reusing a question set. **There is no target number of questions or maximum number of discovery rounds.** Repeat these steps in order.

1. **Ask.** Start a fresh [questioner](questioner.md) with the rulebook and a focus for this round. Withhold the summary, existing questions, key and previous discussions. Request a new batch of player questions. Rotate the focus, beginning with a walkthrough of the entire game.
2. **Check.** Give a different agent the [coverage reviewer instructions](coverage-reviewer.md), completed batch, rulebook, current list, key and coverage map. Reconcile the candidate IDs with the review so none go unchecked. Require a matching ID and rationale for every claimed duplicate. Covering a topic is insufficient if a different ruling, exception or interaction is still untested.
3. **Merge.** Verify the review against the source. Append each distinct missing case and cited answer under a stable ID. Add only the missing part of a partial match. Record a genuinely new unanswered question under a U ID so it stays visible without affecting the accuracy score. Include gaps found by the reviewer or during the map check. Deduplicate within the round and preserve earlier IDs. Save each candidate and its acceptance or rejection rationale in the run ledger.
4. **Count.** Record the focus, candidates checked, IDs added, unresolved additions and consecutive rounds without additions. **Any new case resets the count to zero.** Increment once only after a fresh, fully reviewed batch finds no new cases. Empty batches, wholly out-of-scope questions and reusing an earlier batch cannot advance the count. Complete an interrupted round before continuing.

Vary the challenges across rounds. Try the perspective of a first-time player, a player at a resource limit, and a player disputing a rare interaction. Probe legal and illegal moves, exact thresholds, timing and turn order, hidden information, forced actions, combinations, final turns, scoring, ties and variant overrides. Follow up on gaps in the map. For large games, split a round into batches as needed and count it once after every batch has been reviewed.

**Check scenario premises before freezing.** Ask the independent coverage reviewer to check both the visual inventory and the feasibility of the proposed states. Check starting positions, resources, timing, player counts, versions and prerequisites. Keep explicit legality questions. Correct an accidental impossibility while preserving its intended test. Record the correction and original wording. Log the review even if it finds no changes. Any new ruling or unresolved case restarts discovery. If a frozen prompt or ruling changes, preserve the old version and run the full new benchmark.

For example, rounds adding **5, 0, 0, 2, 0, 0, 0** new cases give counts of **0, 1, 2, 0, 1, 2, 3**. Stop only at three with all in-scope rules mapped to questions or documented uncertainties. If a gap remains, target it before declaring completion. Have a fresh reviewer challenge the map, bank and key against the source, without the summary or reader responses. A new case at this check also resets the count. If independent review is unavailable, report discovery as pending.

Freeze the questions and key for the baseline and retests. If a case proves invalid, explain why and exclude it from both scores. If new cases surface later, reopen discovery and establish a new baseline before comparing scores on the expanded set.

## 3. Freeze, test and repair

Follow the [summary QA guide](../quality/summary-qa/README.md#freeze-each-iteration) from the freeze step through verification. Save the versioned evidence in `docs/quality/summary-qa/<slug>/<date>/`.

1. Export verified IDs and prompts to `questions.json`. Put the matching rulings and citations in `answer-key.json`. Record the coverage map, unresolved cases, candidate decisions, round counts and source review. Hash the questions, key, source and summary snapshot before testing.
2. Give two fresh readers only the same frozen summary and question file. Use [the reader prompt](../quality/summary-qa/README.md#reader-prompt-template) in separate contexts without inherited history. For `--check-only`, supply [the read-only prompt](answerer.md) with the same inputs inline. Keep the key, earlier answers and coverage evidence private from readers.
3. Grade every requested part. Count a pass only for a complete, accurate answer supported by the summary. Keep reader mistakes distinct from summary gaps. In `--check-only` mode report the baseline, coverage and suggested corrections here and stop without writing files.
4. Repair the general rule in the canonical summary. Test the whole set with two new readers after every change. Finish when both readers pass every verified case on the exact final text and a separate source auditor clears that text. Preserve failed attempts. If a required check cannot run, report it as pending.

For example, if a reader says a round of *No Thanks!* ends when the last card is flipped, check the [end-of-round rule](../../extracted/no-thanks-rules.txt#L49-L51). Someone must **take** the card. A summary that says only that the deck is empty needs clarification. If it already states both conditions clearly, record a reader error.

Report the initial and final question counts, additions per round, final consecutive count, unresolved cases, reader scores, changes, audit verdict and evidence links. Three rounds without additions establish coverage under the tested scope. They cannot establish that every possible question has been found.
