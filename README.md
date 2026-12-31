# OPEN rating spec

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/openpickleball/rating-spec/badge)](https://scorecard.dev/viewer/?uri=github.com/openpickleball/rating-spec)

This repository holds the official rating spec for [OPEN](https://github.com/openpickleball), the Open Pickleball Evaluation Network, and the process for changing it.

> **Status:** No official version of the spec exists yet, and no OPEN rating is live. The first version is proposed in [RFC 0012](rfcs/0012-spec-1-0-0.md), which is a draft. The [reference engine](https://github.com/openpickleball/engine) is the reference implementation of the OPEN rating method. Its outputs are not OPEN ratings.

## Start here

- **[How OPEN ratings work](docs/how-ratings-work.md):** the method planned for the pilot in plain language, including its known weaknesses and what is still undecided.
- **[What the pilot runs](docs/pilot-method.md):** the exact engine and settings behind OPEN's pilot ratings, which are not official.
- **[RFC 0012](rfcs/0012-spec-1-0-0.md):** the full proposal for spec 1.0.0, still a draft.
- **[The evaluation](https://github.com/openpickleball/evaluation/blob/main/writeup.md):** how the engine was tested, with the limits first.
- **[The math](https://github.com/openpickleball/engine/blob/v1.2.0/docs/model.md):** every equation in engine 1.2.0, the version proposed.

## What the spec is

The spec says how an OPEN rating is calculated: the inputs it uses, the math, the parameters, and how reliability is reported. Any tool that shows an OPEN rating must conform to it. Anyone can read, fork, and build on the spec, but only the governing board changes the official version, as the [mission charter](https://github.com/openpickleball/.github/blob/main/CHARTER.md) requires.

## Layout

| Path | What it holds |
| --- | --- |
| `docs/how-ratings-work.md` | A plain-language guide to the method planned for the pilot |
| `docs/pilot-method.md` | The engine and settings the pilot uses, which are not a spec version |
| `spec/` | The spec itself, one file per published version |
| `pilot/` | The exact method behind OPEN's pilot ratings, which is not an official version |
| `rfcs/` | Proposals to change the spec, numbered in order |
| `CHANGELOG.md` | Every published version and what changed |

## Changing the spec

Every change goes through a public proposal called an RFC (request for comments). See [rfcs/README.md](rfcs/README.md).

## Versions

The spec uses [Semantic Versioning](https://semver.org/):

- **Major:** a change that can move existing players' ratings, such as a new formula or a changed parameter.
- **Minor:** an addition that leaves existing ratings unchanged, such as a new optional input or a new reported statistic.
- **Patch:** a wording fix or clarification with no effect on any rating.

Each published version records the engine version, the parameter set label (`params_version`), and the parameter fingerprint (`parameter_fingerprint`) that implement it. It may also record the config fingerprint. With these, any published rating can be reproduced from the match ledger and the date of the replay.

## License

The spec and the RFCs are licensed under [CC BY 4.0](LICENSE). See [how OPEN is licensed](https://github.com/openpickleball/.github/blob/main/LICENSING.md).

## Contributing

Read the [contributing guide](https://github.com/openpickleball/.github/blob/main/CONTRIBUTING.md) first. Every commit needs a DCO sign-off (`git commit -s`). If you use AI tools, follow the guide's [AI-assisted contributions](https://github.com/openpickleball/.github/blob/main/CONTRIBUTING.md#ai-assisted-contributions) section. Do not put real player names, contact details, or match histories in an RFC or its evidence. Use made-up or properly de-identified data.
