# How OPEN ratings work

This page explains, in plain language, how OPEN plans to calculate pickleball ratings in its pilot, what it can't tell you, and what is still undecided.

> **These are not official ratings.** No official version of the spec exists yet, and no OPEN rating is live. Any rating you see in the OPEN app is a pilot rating, for testing.
>
> **The numbers here are the ones planned for the pilot:** engine 1.2.0 with parameter set `v2`. [What the pilot runs](pilot-method.md) says what is live now. The proposal for the first official spec, [RFC 0012](../rfcs/0012-spec-1-0-0.md), still uses the older set `v1`, where everyone starts at 3.5 and a rating gap means something else.

## The short version

- **Your rating moves when a score is better or worse than expected.** Winning by itself doesn't move it. You can win and lose a little rating.
- **You have two ratings:** singles and overall doubles. Each is shown from 2.0 to 8.0, and everyone starts at 3.0.
- **Reliability says how much to trust a rating.** It goes from 0 to 100 and is shown next to the rating.
- **The evidence so far is thin.** It comes from one club, and [the method has known weaknesses](#what-we-know-is-weak).
- **You can check the method.** The code, every number it uses, the evaluation report, and the open decisions are public. The [weak points](#what-we-know-is-weak) say what you can't check yet.

## What moves your rating

Before a match counts, the engine (the program that calculates ratings) compares the two teams' ratings. A doubles team's rating is the average of its two players. The gap between the teams gives the share of points each should win:

| The stronger team is ahead by | It should win about |
| --- | --- |
| 0 (even teams) | 50% of the points |
| 0.25 | 56% of the points |
| 0.5 | 62% of the points |
| 1.0 | 73% of the points |
| 2.0 | 88% of the points |

This is a share of the points, **not the chance of winning the match**. A gap of 1.0 means a side-out game of about 11-4.

The table holds for ratings of 2.5 and up. A lower rating is [shown higher](pilot-method.md#what-the-planned-settings-mean) than the engine has it, so that nobody sees a rating below 2.0.

Then it looks at the real score. A team that won a bigger share than expected goes up, and the other team goes down.

### Why did my rating go down when we won?

Because you were expected to win by more. Say your team is rated 0.5 higher, so you should win about 62% of the points in a game to 11:

| Final score | Your share of the points | Your rating |
| --- | --- | --- |
| 11-4 | 73% | Goes up |
| 11-6 | 65% | Goes up slightly |
| 11-7 | 61% | Goes down slightly |
| 11-9 | 55% | Goes down |

It works the other way too. Lose 9-11 to that stronger team and your rating goes up.

### How far it moves

- **New players move faster.** The engine is less sure about them, so each match counts for more. If four new players finish a league match 11-7, the winners go from 3.00 to about 3.12 and the others to about 2.88. For someone who has played many matches and plays often, one match usually moves it by less than 0.1.
- **More trusted matches count for more.** Tournament matches count fully, league matches at 0.9, other verified matches at 0.75, and matches players report themselves at 0.4.
- **Longer matches count for a bit more**, up to a limit.
- **Time off doesn't lower your rating.** It does lower your reliability, and your first matches back can move your rating more.

A mixed, men's, or women's doubles match counts toward your overall doubles rating. Those three also get their own numbers, but they are statistics and not OPEN ratings.

## What reliability means

Reliability goes up as you play more, and as you play with and against more different people. It goes down when you stop playing. It never changes your rating.

Until you have 3 verified matches in singles or in doubles, that rating's reliability stays below 60, however many matches you report yourself. A verified match is a tournament, league, or other match sent in by a verified organizer or an approved app.

A high reliability doesn't mean a rating is right. See [what we know is weak](#what-we-know-is-weak).

## Which matches count

A match counts when it is finished, confirmed, and made up of games to 11, 15, or 21. These don't count:

- a match with games to any other score, such as 7 or 9
- a match that ended in a forfeit or a retirement
- a match that is disputed or voided
- a match on hold because it looks like a duplicate
- a match you reported yourself, until a player from each team has confirmed it

Repeating a self-reported match between the same two teams within 90 days counts for half as much each time. After four, more of them don't count. All kinds of doubles share one count, and singles has its own.

If a match is disputed or voided after it was rated, its effect stays until the next full recalculation. OPEN rebuilds every rating this way from the whole match record. Between those, new matches can update your rating, and it can still change at the next full recalculation. During the pilot, the label on your rating ("Pilot rating", or "Demonstration" in older versions) means that it can still change.

## What a rating can't tell you

- **It isn't a chance of winning.** It predicts a share of the points.
- **It only compares players who are connected.** If two clubs never play each other, a 4.0 in one may not equal a 4.0 in the other.
- **It isn't converted from another rating system.** Everyone starts at 3.0.

## What we know is weak

- **The test data came from one club:** 1,601 doubles matches among 189 players. Nothing shows yet how well this works for singles, for rally scoring, or across many clubs.
- **The settings aren't proven better.** They are the older set `v1` in different units. `v1` showed no measurable gain in accuracy over the engine's placeholder settings. Many of the numbers are starting guesses that haven't been tuned.
- **What a gap of 1.0 means is one person's judgment.** "About 11-4" was chosen, not measured. It is about side-out games, and rally games use it without evidence of their own.
- **Predictions are worst for new players.** In a small sample, they were no better than a coin flip.
- **Partners who always play together get the same rating**, if they started together. The engine can't tell which of them is stronger.
- **Losing on purpose isn't detected.**
- **People working together can inflate a rating** by sending in made-up matches. Self-reported matches have a limit, which slows this down but doesn't stop it. Made-up league matches have no limit, so they can do much more.
- **The settings make cheating pay more.** They move ratings faster than the placeholder settings. In simulations with `v1`, losing on purpose and inflating a rating had 1.9 to 2.6 times the effect.
- **A group that plays only among itself can look reliable** while its average rating stays near 3.0, whatever its real level.
- **Nobody outside the project has reviewed the results**, and the test plan wasn't published before the tests ran, so you can't check what was fixed in advance.
- **The tests on real matches ran on older versions of the engine**, not on 1.2.0, and with `v1`, not `v2`. The simulations, and the checks that compare the evaluation's code with its original numbers, give the same results on 1.2.0 with the settings they first used.

The full results, limits first, are in the [evaluation writeup](https://github.com/openpickleball/evaluation/blob/main/writeup.md).

## What is still undecided

A governing board makes the final decisions, and it hasn't been seated yet. Until it votes, no rating is official. It will decide:

1. Whether to spread ratings further apart than RFC 0012 does, and lower its 2.0 minimum to make room. The settings planned for the pilot do both.
2. Which changes make a new major version of the spec.
3. What happens when a security fix to the engine can't wait for a vote.
4. When to vote. The recommendation is to wait until the engine has been tuned on real matches from OPEN's [pilot](https://github.com/openpickleball/.github/blob/main/PILOT.md).
5. How much evidence a change needs.

## Check it yourself

- **Read the proposal:** [RFC 0012](../rfcs/0012-spec-1-0-0.md) is the full text, with every open decision.
- **Read the math:** [every equation](https://github.com/openpickleball/engine/blob/v1.2.0/docs/model.md), with the function that computes it.
- **See the numbers it uses:** [the parameter list](https://github.com/openpickleball/engine/blob/v1.2.0/PARAMETERS.md#v2), with where each came from.
- **Run it:** the [engine](https://github.com/openpickleball/engine) is free and open source.

### Who can see matches

The match data behind the evaluation isn't public, because it is real people's match history. That is separate from the OPEN app: anyone signed in to the app can see a player's confirmed matches, singles and doubles ratings, and rating history. That includes players aged 13 to 17, and there is no setting to hide them.

The examples on this page come from engine 1.2.0 with parameter set `v2`. On December 31, 2026, the live service still ran engine 1.1.0 with `v1`.
