# Plan: Say where live rating updates must be labeled provisional (issue #17)

Risk tier: Medium. Two Markdown files and no code, but it changes a rule proposed in RFC 0012, and no test can check the claims.

Domain skills: `humanizer`: invoke, for the changed prose. Django, API, email, React, Expo, authentication, and data skills: not applicable, because the change is Markdown.

## What the sources say (checked 2026-12-27)

All backend links use commit 8e4a332b53fe8b6f1279c0b2c6be66fb97cde007, the merge of backend#869.

| Claim | Source | Result |
| --- | --- | --- |
| backend#869 is merged | `gh pr view 869 -R openpickleball/backend`: merged 2026-12-27 | True |
| The API, the webhooks, and the data export carry `provisional` | `openapi/openapi.json` (`LookupRatingOut`, `RatingHistoryItemOut`, `RankingEntryOut`, `ExportRatingOut`), `apps/webhooks/payloads.py` | True |
| The card and the email do not say "Provisional" | ADR 0167, `apps/embed/templates/embed/card.html`, `templates/ratings/email/` | True in the code. The latest release, v0.2.0 (2026-12-19), is older than the merge: its card says "Provisional" and "Demonstration", not "Pilot rating", and it has no rating change email |
| The pilot label tells readers that a rating can change | The card says "Pilot rating" and "Pilot ratings can change." The email says "Your number may change as we refine the system." | True. Neither mentions the next recalculation |

## Decision by the steward

After the pilot label goes away, a reader must be told that a rating holds live updates, in plain words and without requiring the word "provisional". Decided and approved with this plan on 2026-12-27.

## Acceptance criteria

1. The guide no longer says a result is "labeled provisional". It says a rating updated between full recalculations can still change at the next one, and that the pilot label tells readers ratings can change during the pilot.
2. RFC 0012 says where the label for live updates must appear: in data, and on anything a reader sees.
3. RFC 0012 says whether a reader must be told after the pilot label goes away, and in what words.
4. The rules table agrees with that rule and states what the backend does and lacks.
5. No other proposed rule, parameter, or board decision changes.

## Files that change

- `docs/how-ratings-work.md`, line 72. Replace the last sentence with: "Between those, new matches can update your rating, and it can still change at the next full recalculation. During the pilot, the "Pilot rating" label tells you that ratings can change."
- `rfcs/0012-spec-1-0-0.md`
  - Line 108: "**Between replays, a tool may show live updates**, but only if it labels them in both places below, and only if they were made with the same engine version, parameter set, and fingerprint." Then two nested bullets:
    - "**In data**, such as an API, a webhook, or an export, a field marks each rating that holds live updates as provisional."
    - "**Where a reader sees the rating**, such as a page, a card, or an email, plain words next to it say that it can still change. Suggested words: "Includes recent matches. Can change at the next full recalculation." The word "provisional" is not required. During the pilot, the pilot label covers this. It goes away when official ratings launch, so from then on each tool needs words like these."
  - Line 111: add ADR 0167 to the sources, and say that it leaves open whether readers need words of their own after launch, so the rule for readers is this RFC's proposal.
  - Line 232, rule: "**Live updates between replays are labeled, in data and for readers.**" State: "**Partly built.** OPEN's API, webhooks, and data export carry the `provisional` field. In the backend's code, the rating card and the rating change email do not tell a reader which ratings hold live updates. During the pilot, the pilot label covers this. The latest release on 2026-12-27, v0.2.0, is older than that code, and its card still says "Provisional". The words for readers must be built before official ratings launch." Sources: ADR 0031, ADR 0167, the API schema, and the webhook payload at 8e4a332 (the schema does not describe webhooks), and the card at v0.2.0.

Not changed: line 230, which uses "provisional rating" for a rating that holds live updates, the same meaning as the new line 108. The 2026-12-25 plan, which records history.

## Order of work

1. RFC 0012. 2. The guide. 3. The checks below.

## Risks

- The riskiest edit is the reader rule, because it binds every tool that shows an OPEN rating. The board still decides on the whole RFC.
- "Provisional" has a second meaning in the backend's API text (a rating that is not established). The RFC uses only the live update meaning.
- The guide is ahead of the live service until the next backend release.

## Proof

There is no test suite, so nothing to freeze.

| Criterion | Check |
| --- | --- |
| 1 | `grep -n -i provisional docs/how-ratings-work.md` finds nothing. On `main` it finds line 72 |
| 2, 3, 4 | Read line 108 and the table row together, against the sources above |
| 5 | Read the diff |
| Links | Every added link returns 200, and every relative link and anchor resolves |

Live drive: none. The change is text.
