# No Thanks! coverage

This run covers [Mayfair version 1.0](../../../extracted/no-thanks-rules.txt), including Hidden Tiger and Amigo. Q IDs refer to the [questions](questions.md) and [key](key.md). U IDs are open questions excluded from scoring.

Both readers passed **52/52** on the revised summary. The [completed evaluation](../../quality/summary-qa/no-thanks/2026-12-12/README.md) includes the baseline, repairs, retest and independent source audit.

## Rulebook coverage

| Topic | Cases |
| --- | --- |
| Objective, contents, player range and game length | Q09, Q11–Q13 |
| Setting aside cards, deck layout and first reveal | Q02, Q14 |
| Token allocation for all player counts, privacy and first player | Q01, Q15–Q17, U01 |
| Taking, passing, repeated turns and exhausting personal or shared supplies | Q03–Q05, Q18–Q23, Q46–Q47, Q49 |
| Public information, overlapping cards and risks of passing or waiting | Q06, Q24–Q26 |
| Last card, passing on it and final token collection | Q07, Q27–Q28 |
| Runs, isolated cards, gaps, run extensions and numerical limits | Q08, Q29–Q32 |
| Token deduction, zero tokens, negative scores and no cards | Q08, Q28, Q33–Q34, Q50 |
| Subsequent rounds, cumulative winner and ties | Q09, Q35, Q48, U02 |
| Hidden Tiger setup, timing, forced actions and scoring | Q10, Q36–Q41, Q51–Q52, U04 |
| Amigo player count, tokens, both removal options and scoring | Q42–Q45 |
| Combining variants | U03 |

## Unresolved questions

| ID | Player question | Why it stays open |
| --- | --- | --- |
| U01 | Who starts if two players received their most recent gifts at the same time? | Setup, line 31, gives only the most recent gift rule. |
| U02 | How do we break a tie for the lowest cumulative total? | End of Game, lines 89–91, gives no tiebreaker. |
| U03 | Can we combine Hidden Tiger with Amigo? If so, could a deliberately removed card become someone's private card? | The variants on lines 106–119 give separate setup instructions without a combined procedure. |
| U04 | Must I reveal an unplayed Hidden Tiger card when the round ends? | Lines 43–48, 58–88 and 108–112 cover public cards and scoring but give no reveal procedure for unused private cards. |

## Examples of review decisions

- **Already covered.** Asking to borrow one of eight tokens on the active card tests the same decision as Q03 with three tokens. Both start with an empty personal supply.
- **New interaction.** Q05 asks how to pass and Q07 asks when a round ends. Q27 separately tests whether a player can pass when the deck is empty.
- **Partial match.** Q10 establishes the score for an unused Hidden Tiger card. A question about both scoring and revealing that card added U04 because the rules leave the reveal procedure open.

## Discovery rounds

The initial set was Q01–Q10. Each row represents a fresh batch and an independent review against the list as it stood that round.

| Round | Focus | Candidates checked | New verified IDs | New unresolved IDs | Consecutive rounds with no additions |
| --- | --- | ---: | --- | --- | ---: |
| 1 | Full walkthrough and both variants | 52 | Q11–Q48 | U01–U03 | 0 |
| 2 | Resource limits, forced actions, hidden cards and last turns | 38 | Q49 | U04 | 0 |
| 3 | Scoring disputes, worked examples and variant interactions | 44 | Q50–Q52 | None | 0 |
| 4 | Teaching a first game and starting later rounds | 35 | None | None | 1 |
| 5 | Hidden Tiger and Amigo exceptions and combinations | 21 | None | None | 2 |
| 6 | Disputes involving several rules and advice from the rulebook | 18 | None | None | 3 |

Across six rounds, the reviewer checked 208 candidates. The final set has 52 scored questions and four unresolved questions. The last three rounds added no cases.

## Historical single-reader baseline

A fresh reader answered Q01–Q52 from the [summary](../../../rules/N/no-thanks.md) at commit `4fa2ff5`. It passed **47 of 52 questions (90.4%)**. U01–U04 were excluded. This read-only pilot predates the switch to the current two-reader protocol. The summary passed structural validation and was left unchanged.

| Miss | What the reader answered | Finding and suggested action | Rulebook lines |
| --- | --- | --- | --- |
| Q12 | Gave the player count and time but found no age. | Add the listed age of 8 and up to the game details. | 53–56 |
| Q25 | Said the instructions tell players to overlap cards, without clarifying whether they must. | Clarify that cards stay visible and overlapping a run is optional. | 43–48 |
| Q26 | Said any needed card might be missing. | The answer omitted how the risk changes. Explain that needing more cards makes a gap less likely to close. | 102–105 |
| Q38 | Allowed the play but said flipping a replacement starts a new turn. | Correct the turn description. The same turn continues, so the player can still play their secret card. | 38–42, 108–112 |
| Q46 | Said a player could be forced to take several cards because the first had no tokens. | Reader error. Spending the last token passes play away. The pass that returns play always puts a token on the card. Keep the existing payment and collection rules. | 28–31, 33–42 |
