# Pilot specs

Each file here is the exact method behind the ratings in OPEN's [pilot](https://github.com/openpickleball/.github/blob/main/PILOT.md). A pilot rating names its file in `spec_version`.

**A pilot spec is not an official version of the rating spec.** Official versions live in [`spec/`](../spec/README.md), only the governing board can approve one, and none exists yet.

| Pilot spec | Engine | Parameter set | Parameter fingerprint |
| --- | --- | --- | --- |
| [`pilot-1`](pilot-1.md) | 1.2.0 | `v2` | `90cd033631e6dc04` |

A file here means that the method is published, not that it is live. [What the pilot runs](../docs/pilot-method.md) says what is live.

## Rules

- **The interim steward publishes a pilot spec,** through a pull request. It does not go through the [RFC process](../rfcs/README.md), because it changes no official version.
- **It is published before it is used.** The pull request merges, a tag with the same name is made, and only then does OPEN's backend name it.
- **It never changes after that.** A new engine version, a new parameter set, or a change to which matches count or what is shown gets the next number.
- **The names are not version numbers of the official spec.** `pilot-1` is not a draft of 1.0.0, and it promises nothing about it.
- **When official ratings start,** OPEN calculates every rating again under the official spec. Pilot specs stay here as a record.
