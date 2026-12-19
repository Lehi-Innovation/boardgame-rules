# Coordinator prompt for rules summary QA across games

Choose a list or an ongoing queue below, then paste the text block into a local Codex chat. The prompt authorizes creating and coordinating game chats through completion. Git commits and pushes require separate instructions.

```text
Coordinate the rules-summary QA process in a rolling queue. Create one separate
local Codex chat per game. Continue until the selected games finish or I stop
the queue.

GAMES (choose one)
- <list of game names or collection slugs>
- Ongoing until I say stop. Start with docs/quality/top200.yaml in rank order,
  then other catalog games with usable local sources. Skip previously assigned
  games unless I ask for a revisit. Record unsuitable sources for later recovery.

SETTINGS:
- Repository: /home/jonny/projects/boardgame-rules
- Keep up to three games active. Before each new assignment, count all active
  games, including those awaiting a retest. If a lower limit takes effect,
  let games in progress finish and wait until the count falls below the limit.
  Fill openings individually, checking the count after each dispatch.
- Use the requested model and effort when specified. Otherwise use consistent
  inherited defaults. Distinguish requested settings from confirmed runtime data.
- Cover the complete supplied rules and included variants. Record missing
  sources and excluded modes or expansions explicitly.
- Use the Rules Eval discovery loop for every bank. There is no question quota.
- Do not commit or push unless I separately request it.

LOCAL REFERENCES
Read these before dispatching, and give their absolute paths to every game chat:
/home/jonny/projects/boardgame-rules/CLAUDE.md
/home/jonny/projects/boardgame-rules/docs/rules-evals/README.md
/home/jonny/projects/boardgame-rules/docs/rules-evals/history.md
/home/jonny/projects/boardgame-rules/docs/quality/summary-qa/README.md

Use this completed example for artifacts and methodology, not a question quota:
/home/jonny/projects/boardgame-rules/docs/quality/summary-qa/heat-pedal-to-the-metal/2026-11-04/coverage-expansion-01/README.md

AUTHORIZATION AND CHAT COORDINATION
I explicitly authorize you to create the game chats, launch their reader and
reviewer subagents, and send continuation or corrective messages to the game
chats created for this queue. Use real separate chats for games, not merely
subagents in this coordinator chat. Readers and reviewers within a game should
be subagents of its game chat, not additional sidebar chats.

Use list_projects to identify this repository, then create_thread with that
project, the local environment, the configured model/effort, and a clear title
such as "Rules QA — <game>". Discover and follow the tools' actual schemas.
Use the existing local checkout; do not create worktrees for this request.

Resolve the exact collection slug, edition and authoritative source files before
dispatch. Deduplicate games and do not assign the same summary to two workers.
Check for an existing active owner of a requested game; queue that game rather
than starting a conflicting editor. If a name cannot be resolved uniquely from
the catalog, ask only for the missing identification while continuing other games.

Keep a manifest under docs/quality/summary-qa/batches/<unique-run-id>/ with
assigned paths, start and finish timestamps including offset, method version,
status, counts, scores, audit, report link and any blocker. Keep private host
and chat IDs in the local sessions.lock file. Reconcile the live sessions and
saved assignments before resuming. Reuse active work. Count a game waiting on
a required retest as active. If a game needs external input, record exactly what
is missing, leave it incomplete and fill its slot while the queue is open.
Before each dispatch check whether the user has closed the queue. If the user
wants current games to finish, record the cutoff time and active games, disable
new assignments and finish those games including repairs, retests and catalog
checks. Preserve progress and stop active work only if the user requests that.

Review findings as games finish. Update the workflow when a gap can recur.
Maintain docs/rules-evals/history.md with dated changes, reasons, affected
versions and specific recheck instructions. Record each game's method in the run
list. Keep old results and link a later review separately. Tell active workers
about relevant changes. Credit the new method only when its evidence exists.

Creation is asynchronous: wait for actual worker progress. Monitor using compact
wait_threads snapshots with cursors and bounded waits. Inspect a chat in detail
only when necessary. If a worker stops before meeting the criteria, inspect its
evidence and send a targeted continuation when it is idle. Keep processing other
games while one needs source material or user input. Workers should report in
their own chats and files; they do not need to send messages back to this chat.

INCLUDE THIS WORKER BRIEF IN EVERY GAME CHAT
Identify the assigned game, summary, source files and unique output directory
explicitly in its initial prompt, then include all the following requirements.

1. Follow the local QA guide. Read the complete authoritative source for the
   exact edition and scope. Inspect the source PDF when text extraction or
   diagrams are insufficient. Do not invent rules or treat the summary as its
   own authority. If an essential ruling cannot be sourced, record the precise
   gap and what would resolve it; do not quietly skip it or declare success.

2. Start from the existing questions and key, or an empty set for a new game.
   Write expected answers with precise source references before readers see
   any questions. Retain every valid case across versions.

3. Expand the bank. Map procedural source passages to questions.
   Accept a new question only for a new rule, a rule-defined outcome branch, or
   an interaction where timing, priority or an exception changes the ruling.
   Reject cosmetic rewording, changed numbers within an already covered branch,
   and mechanical recombinations without a distinct timing or exception issue.
   Preserve earlier IDs, wording and answers in each expanded bank version.

4. Keep a coverage map and acceptance/rejection ledger. For each round, a fresh
   questioner works from the source and a separate reviewer checks each candidate
   against the bank. Follow docs/rules-evals/README.md until three consecutive
   complete rounds add no new cases. Any addition, including a new unresolved
   question, resets the count. Map every core procedural passage. Then have a fresh
   source/coverage reviewer challenge the bank and key, without seeing the summary
   or reader outputs. Have it verify the visual inventory and scenario premises
   in the Rules Eval guide. If it finds a real gap, reopen the stopping check.
   Heat's 47 questions illustrate one game. Choose coverage by rule and interaction.

5. Freeze the complete bank and key. Run two fresh blind reader subagents
   with fork_turns="none" and the same settings.
   Give each only a frozen summary snapshot and question file, using the guide's
   reader prompt. Exclude sources, keys, earlier responses, grades, reviewer
   findings, parent history, browsing and prior game knowledge. Verify actual
   settings from runtime metadata where available. Disclose unconfirmed values.

6. Compare every requested part of every answer against the fixed source-backed
   key. Record correct, partial and incorrect separately, with per-question
   evidence and reasons. Judge the answer, not its confidence/support label.
   Each answer must resolve all its requested parts; do not borrow missing facts
   from another answer to manufacture a pass. Accept equivalent wording, but
   retain material omissions, unsupported guesses, wrong rulings and contradictory
   caveats as findings. Seek fresh independent adjudication if a case is borderline.

7. Repair summary gaps and ambiguities using general source-supported rules,
   not an appended answer key. Freeze the next version and rerun the entire bank
   with two new readers. Keep questions and expected answers fixed throughout
   each repair series. Preserve all failed iterations and raw outputs. Explicitly
   version a genuine source/key correction rather than changing the target silently.
   Continue until both readers answer the entire bank completely and correctly.

8. Confirm both readers independently score N/N with zero partial, unresolved
   or incorrect answers and no unsupported guesses replacing summary coverage.
   Do not relax grading, remove hard questions or reuse informed readers to pass.

9. Obtain an independent final source audit from a fresh reviewer that has not
   authored the repairs or seen the questions, key or reader responses. Give it
   only the final summary and authoritative source. Resolve findings before
   claiming PASS. If repairs or audit feedback change the summary after a passing
   pair, rerun the full bank on that exact new text and update the audit as needed.
   If audit feedback reveals an untested core rule, reopen coverage expansion.

10. Save evidence under the assigned unique
    docs/quality/summary-qa/<slug>/<run-id>/ directory: readable question/answer
    bank, separate question and key JSON, source references, coverage/rejection
    ledger, reviewer reports, input hashes, every frozen summary and question
    copy, raw reader responses, detailed grades, actual model provenance, diffs,
    source-audit outcomes, validation results and a readable final report.
    Never overwrite historical runs. Confirm original entries and hashes remain
    intact within their benchmark versions, every expected ID appears once per
    reader, and the final snapshot matches the canonical summary byte for byte.

SHARED WORKTREE RULES
Give each game chat exclusive ownership of rules/<its-slug>.md and its assigned
QA output directory. All workers may read shared documentation and sources.
Workers must not edit another game's files, shared instructions, games.yaml,
games.json, index.md, global audit registries or shared scripts; must not run
global regeneration/stamping jobs; and must not commit, push, switch branches,
reset or discard other work. These constraints override generic shared-file
regeneration steps in the guide. If another process changes an assigned source
or summary unexpectedly, preserve the evidence and coordinate before overwriting.

Keep shared catalog and audit updates in this coordinator chat. As each worker
finishes, inspect the evidence, record its actual independent source verdict
and stamp only that game. If the file changes, have the same game chat arrange
new readers and a source audit of those exact bytes. Once verified, release the
slot and launch the next game. Serialize shared index and manifest updates,
preserving unrelated changes. Run collection checks alongside ongoing work.

Validate each changed summary and its artifacts. Use temporary regenerated files
or targeted comparisons when the checkout contains unrelated work; do not rewrite
shared files blindly. Report a genuine validation problem and its scope instead
of hiding it or attributing another game's failure to a completed worker.

COMPLETION AND REPORTING
A game is complete only when its coverage stopping rule and independent coverage
review hold, both final readers score N/N on the full unchanged bank, the
independent source audit is PASS, and saved evidence verifies the exact canonical
summary, source/key integrity, reader provenance and relevant repository checks.
Treat a partial or missing result as incomplete.

Report a table of game, question count, iterations, both reader scores, source
audit, status, and links to its chat and final report. Include concrete blockers
for unfinished games and a rolling report with evidence paths. Describe coverage
as working saturation within each documented source/scope, not a proof of every
conceivable scenario or an exhaustive model-accuracy claim. Keep working until
every game is complete or genuinely awaiting identified external input.
```
