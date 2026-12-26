# Plan: Docs drift review 2026-12-26 (issue #14)

Risk tier: Medium. Four Markdown files and no code, but no test can check the claims, and the facts come from three repositories and the live service.

Domain skills: `humanizer`: invoke, for the changed prose. Django, API, React, Expo, authentication, email and data skills: not applicable, because the change is Markdown.

## What the sources say (checked 2026-12-26)

| Claim | Source | Result |
| --- | --- | --- |
| Backend `main` pins engine 1.1.0 | `pyproject.toml` at da782090705fd85e8c8a861fd19d3b33cc533328 (backend#843) and at 1d83a1f0 | True |
| The live service runs engine 1.1.0, as the issue suggests | `GET https://api.openpb.org/api/v1/status/ratings` gives `"engine_version": "1.0.0"`. Latest release v0.2.0 (dc1670b9) pins 1.0.0 | False |
| Nothing in the evaluation was run on 1.1.0 | Evaluation `README.md` line 64 and `METHOD.md` line 364 at c014d42fe7568fff043aa33f20c4a99e367ff6fd: the published simulations and the parity tests give the same numbers on 1.0.0 and 1.1.0 | False |
| The real-data results were rerun on 1.1.0 | `writeup.md` did not change between 782c258 and c014d42, and names a rerun on 1.0.0 only | No evidence of it |
| RFC 0012 is open for comment on pull request 12 | `gh pr view 12`: merged 2026-12-25, no comments. The RFC's status is Draft | Stale |

## Decisions by the steward (2026-12-26)

- No call for public comment on RFC 0012 for now, and no comments issue. OPEN is preparing its pilot and has no users yet.
- The engine wording follows what is deployed, not only what is merged. This departs from the fix the issue proposes. Approved with this plan.

## Acceptance criteria

1. RFC 0012 and the guide say that the backend's code has moved to engine 1.1.0, and that the live service still ran 1.0.0 on 2026-12-26.
2. The reliability row does not claim that the rule is in use on the live service.
3. RFC 0012 and the guide say what was rerun on 1.1.0 (simulations and parity tests) and that the real-data results were not.
4. No page says RFC 0012 is open for comment or asks for comments on it. Links to the RFC open its file, not pull request 12.
5. `rfcs/README.md` allows a draft RFC to be merged before the board is seated, and says that merging it approves nothing.
6. No proposed rule, parameter, or board decision in RFC 0012 changes.

## Files that change

- `rfcs/0012-spec-1-0-0.md`
  - Line 18: the reliability rule is in engine 1.1.0. The backend's code uses that release, but the live service still ran 1.0.0 on 2026-12-26.
  - Line 25: replace "so the public can comment on it now and the board can vote on it once it is seated" with "so the pilot can test it and the board can vote on it once it is seated".
  - Line 43: retitle to "The real-data results have not been rerun on engine 1.1.0." Add that the published simulations and the parity tests give the same numbers on both, linked at c014d42.
  - Line 125: replace "so that people can comment on exact values now" with "so that people can check exact values now". Added during the work, because criterion 4 covers it and the grep does not find it.
  - Line 234: "Built in engine 1.1.0, not yet live in OPEN's service." Link the pin at da78209 and v0.2.0's pin of 1.0.0.
  - Line 321: replace "opens public comment early, on the method" with "puts the method and the rules, as well as the numbers, in writing before the pilot".
- `docs/how-ratings-work.md`
  - Line 5: link the RFC file and drop "and anyone can comment on it".
  - "The tests ran on older versions of the engine" bullet: say the real-match tests did, and that the simulations and the parity tests (in plain words, the checks that compare the evaluation's code with its original numbers) give the same results on 1.1.0.
  - Lines 105 and 107: retitle the section "Check it yourself" and replace the comment bullet with "Read the proposal", linking the file.
  - Line 116: keep it true. Say the live service still ran 1.0.0 on 2026-12-26 and that the move to 1.1.0 is built but not deployed.
- `README.md`, lines 7 and 12: link the file, say the RFC is a draft, and drop both calls for comment.
- `rfcs/README.md`, steps 4 and 5: until the board is seated, a draft may be merged so that it can be used and corrected. It keeps the status Draft, and merging it approves nothing.

Not changed: the other links to backend commit 939c416, which are permanent and still support their sentences. Step 3 of the RFC process, which describes comment on future RFCs. The RFC's "Discussion issue" line, which records history. RFC line 331, "Review comes from public comment", which describes the general process and does not invite comments now.

## Order of work

1. RFC 0012. 2. The guide. 3. The two READMEs. 4. The checks below.

## Risks

- The riskiest claim is what the live service runs, because the next deploy makes it stale. Each such sentence carries its date.
- Overstating the evaluation. The rerun covers simulations and parity tests, not real matches.
- Dropping the invitation to comment could read as closing the process. Step 3 of `rfcs/README.md` stays.

## Proof

There is no test suite, so nothing to freeze.

| Criterion | Check |
| --- | --- |
| 1, 2 | Query the status endpoint again just before the pull request opens |
| 3 | Read the linked lines at c014d42 |
| 4 | `grep -rn -i "pull/12\|open for public comment\|comments are welcome\|anyone can comment on it" README.md docs/how-ratings-work.md rfcs/0012-spec-1-0-0.md` finds only historical text |
| 5, 6 | Read the diff |
| Links | Every added or changed link returns 200, and every relative link and anchor resolves |

Live drive: none. The change is text.
