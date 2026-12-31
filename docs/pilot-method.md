# What the OPEN pilot runs

This page names the exact method behind the ratings in OPEN's pilot, so that anyone can check it.

> **Pilot ratings are not official OPEN ratings.** No official version of the spec exists. Only the governing board can approve one, and it hasn't been seated. Pilot ratings are for testing. They may be wrong, and they can change a lot. Please don't use one to decide who can enter an event. The [pilot notice](https://github.com/openpickleball/.github/blob/main/PILOT.md) has the details.

## The settings

Checked on December 31, 2026. The pilot had not opened. **The planned settings are not final until they run on the live service,** and this page needs another check against it before the pilot opens.

| | Planned for the pilot | Live service on December 31, 2026 |
| --- | --- | --- |
| Engine version | [1.2.0](https://github.com/openpickleball/engine/tree/v1.2.0) | [1.1.0](https://github.com/openpickleball/engine/tree/v1.1.0) |
| Parameter set | [`v2`](https://github.com/openpickleball/engine/blob/v1.2.0/PARAMETERS.md#v2) | [`v1`](https://github.com/openpickleball/engine/blob/v1.1.0/PARAMETERS.md#v1) |
| Parameter fingerprint | `90cd033631e6dc04` | `f9149f3c38a01efc` |
| Source | OPEN's backend code, not released yet: [engine](https://github.com/openpickleball/backend/blob/e371503caa3cabc25c43e7b222ffe6e470d708f3/pyproject.toml), [parameter set](https://github.com/openpickleball/backend/blob/e371503caa3cabc25c43e7b222ffe6e470d708f3/config/settings.py) | Engine: the [public status](https://api.openpb.org/api/v1/status/ratings). Parameter set: [backend release 0.3.0](https://github.com/openpickleball/backend/blob/v0.3.0/config/settings.py) |

The engine is the program that calculates ratings. A parameter set is the list of numbers it uses, and the fingerprint is a short code worked out from those numbers. You need the engine version too, because a new version can change a rule without changing the fingerprint.

The plan is to release `v2` [before the pilot opens and before any match counts](https://github.com/openpickleball/backend/blob/e371503caa3cabc25c43e7b222ffe6e470d708f3/docs/adr/0178-load-parameter-set-v2.md#order). On December 31, 2026, the public status showed no rating update yet.

**The exact method is frozen in the pilot spec [`pilot-1`](../pilot/pilot-1.md).** It is not an official version of the spec.

**On December 31, 2026, the status still said `"spec_version": "1.0.0rc1"`.** That is a placeholder, and no such version exists. The plan is for ratings to name `pilot-1` instead, before any match counts ([backend#982](https://github.com/openpickleball/backend/issues/982)).

## What the planned settings mean

- **You have two ratings:** singles and overall doubles.
- **Everyone starts at 3.0.** Nothing is converted from another rating system.
- **A gap between two teams predicts a share of the points,** not the chance of winning:

  | The stronger team is ahead by | It should win about |
  | --- | --- |
  | 0.5 | 62% of the points |
  | 1.0 | 73% of the points (a side-out game of about 11-4) |
  | 2.0 | 88% of the points |

- **No rating is shown below 2.0.** The engine keeps ratings down to 0.0. One below 2.5 is [shown higher](https://github.com/openpickleball/engine/blob/v1.2.0/docs/model.md#the-shown-rating) than the engine has it, so the table holds only for ratings of 2.5 and up.

## How this relates to the proposed spec

[RFC 0012](../rfcs/0012-spec-1-0-0.md), the draft of spec 1.0.0, proposes the same engine and parameter set. It approves nothing: the board can still change or decline it.

The draft used `v1` until December 31, 2026. Under `v1`, everyone starts at 3.5 and a gap of 1.0 means about 91% of the points.

`v2` is `v1` in different units. It is not more accurate: until a rating reaches an end of the scale, both make the same predictions. Never compare a `v1` rating with a `v2` one.

## What we know is weak

- **The evidence is thin.** `v2` takes its fitted numbers from `v1`, which was fitted on one club's matches. `v1` showed no measurable gain in accuracy over the engine's placeholder settings.
- **No evaluation of `v2` on real matches is published.** The check that it predicts the same as `v1` used made-up matches.
- **The size of a point is a judgment.** One person chose "a 1.0 gap means about 11-4". It is about side-out games, and rally games use it without evidence of their own.
- **Groups that never play each other can't be compared,** even if their numbers match.

The guide to [how OPEN ratings work](how-ratings-work.md) lists [more weaknesses](how-ratings-work.md#what-we-know-is-weak), and the engine lists [those of `v2`](https://github.com/openpickleball/engine/blob/v1.2.0/PARAMETERS.md#known-weaknesses).

## Check it yourself

- **The math:** [every equation in engine 1.2.0](https://github.com/openpickleball/engine/blob/v1.2.0/docs/model.md).
- **The numbers:** [the `v2` file](https://github.com/openpickleball/engine/blob/v1.2.0/src/open_engine/params/v2.json).
- **The tests on real matches:** [the evaluation](https://github.com/openpickleball/evaluation/blob/main/writeup.md), with its limits first.
- **The fingerprint:** with [uv](https://docs.astral.sh/uv/) installed, this prints `90cd033631e6dc04`:

  ```sh
  uv run --no-project --with openpickleball-engine==1.2.0 python -c 'from open_engine import Config; print(Config.published("v2").parameter_fingerprint())'
  ```

You can't recalculate the pilot's ratings yourself, because the match record behind them isn't published. It is real people's match history.
