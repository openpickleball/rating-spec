# CLAUDE.md

This repository holds the OPEN rating spec, its RFCs, and a plain-language guide. It is all Markdown: there is no code, build, or test suite. The [README](README.md) describes the layout, and [rfcs/README.md](rfcs/README.md) describes how the spec changes.

## Rules

- Check every claim about the engine, the backend, or the evaluation against its source. Link to a tag or a full commit SHA, not to `main`, when the claim depends on a version.
- Sign off every commit (`git commit -s`). The `DCO` check rejects a pull request with an unsigned commit.
- Follow the organization's [contributing guide](https://github.com/openpickleball/.github/blob/main/CONTRIBUTING.md) for commit messages, pull requests, and AI disclosure.

## Git exception

This section overrides a contributor's global no-commit rule for the `/work-issue` workflow only.

- The workflow may commit (`git commit -s`, with explicit paths) and push, but only on the `issue-<N>-*` branch it creates or resumes.
- After a rebase it may push that branch with `--force-with-lease`. It never force-pushes any other branch.
- It may open a pull request against `main`, edit its description, label it (creating the `ready-for-review` label if it does not exist), and reply to review comments on it.
- It never commits or pushes to `main`, never merges, and never enables auto-merge. A human reviews and merges every pull request.
