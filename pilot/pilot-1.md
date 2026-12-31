# Pilot spec `pilot-1`

This is the exact method behind an OPEN pilot rating whose `spec_version` is `pilot-1`.

> **This is not an official OPEN rating spec, and pilot ratings are not official OPEN ratings.** The governing board has not approved this method. Only the board can approve an official version, and it has not been seated. The interim steward publishes this file so that anyone can check a pilot rating. Pilot ratings are for testing. They may be wrong, and they can change a lot.

This file never changes once the tag `pilot-1` exists. A different method gets a new file, such as `pilot-2`.

## The reference

A `pilot-1` rating is what this engine calculates with this parameter set:

| Item | Value |
| --- | --- |
| Engine package | [`openpickleball-engine` 1.2.0](https://pypi.org/project/openpickleball-engine/1.2.0/) |
| Wheel, SHA-256 | `38e4f0bbd3512075ed24e017697968b3e3760eae27834d22f452664a7b542ff8` |
| Engine tag and commit | [`v1.2.0`](https://github.com/openpickleball/engine/tree/v1.2.0), commit `50a6bcaab4dac849f251f13221b6bee6e5b20213` |
| Parameter set | [`v2`](https://github.com/openpickleball/engine/blob/v1.2.0/src/open_engine/params/v2.json), loaded with `Config.published("v2")` |
| Parameter fingerprint | `90cd033631e6dc04` |

The written method is [docs/model.md](https://github.com/openpickleball/engine/blob/v1.2.0/docs/model.md) at that tag. If it and the engine disagree, the engine's output is what the pilot used. The sections below are a summary. The tag has the full text.

## Which ratings

There are two pilot ratings: singles and overall doubles. The engine also calculates mixed, men's, and women's doubles. Those are statistics, not ratings of their own.

## Which matches count

1. **The match is confirmed** in OPEN's record when the calculation runs. A voided or disputed match is left out.
2. **It is not on hold** as a possible duplicate.
3. **The engine accepts it.** It was completed, its games were to 11, 15, or 21, and a self-reported match was confirmed by a player on each team. After four self-reported matches between the same two teams within 90 days, more of them do not count. The engine's document lists [every check](https://github.com/openpickleball/engine/blob/v1.2.0/docs/model.md#when-a-match-does-not-count).

How OPEN confirms a match, settles a dispute, or clears a possible duplicate is not part of this spec.

## How a rating is calculated

- **Start.** Every player starts at 3.0 in each rating. No rating comes from another rating system.
- **Expected result.** A team's rating is the average of its players' ratings. The gap between two teams gives the share of the points each should win. A gap of 1.0 means about 73% of the points, or a side-out game of about 11-4. This is not the chance of winning.
- **Update.** A team that wins a bigger share of the points than expected goes up, and the other team goes down. A player's rating moves more while the engine is less sure of it, and more for matches that carry more weight.
- **Range.** The engine keeps ratings from 0.0 to 8.0.

## The number shown

A rating of 2.5 or more is shown as it is. A lower one is shown higher, so that nobody is shown a rating below 2.0. The engine's function is `shown_rating`:

```text
shown = R                                   when R >= 2.5
shown = 2.0 + 0.5 * exp((R - 2.5) / 0.5)    when R < 2.5
```

The calculation always uses the engine's own rating, never the shown one.

## Reliability

Each rating has a reliability from 0 to 100, calculated by the same engine. It stays below 60 until the player has 3 tournament, league, or other verified matches in that rating. It never changes a rating.

## Full recalculations and live updates

A full recalculation rebuilds every rating from the whole match record. Its result replaces what was there. Between two of them, a new match can update a rating at once. OPEN's API marks a rating that holds such updates with `provisional`.

A match that is disputed, voided, or put on hold after it was rated keeps its effect until the next full recalculation.

## Known limits

- The fitted numbers in `v2` come from `v1`, an earlier set fitted on one club's matches. `v1` showed no measurable gain in accuracy over the engine's placeholder settings.
- When this file was written, no evaluation of `v2` on real matches was published.
- "About 11-4" is one person's judgment, not a measurement.
- Ratings from groups that never play each other cannot be compared.

The engine's register has [the known weaknesses of `v2`](https://github.com/openpickleball/engine/blob/v1.2.0/PARAMETERS.md#known-weaknesses), and its README has [the ways a rating can be gamed](https://github.com/openpickleball/engine/blob/v1.2.0/README.md#known-limitations).
