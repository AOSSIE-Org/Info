# Contributing to AOSSIE

This is how we work together. It applies to every repository in
[AOSSIE-Org](https://github.com/AOSSIE-Org), whose `CONTRIBUTING.md` files point here. A
project's `README.md` or `AGENTS.md` may add project-specific rules (setup, tests, issue
assignment); where they differ, the project's rules win.

By taking part you agree to our [Code of Conduct](CODE_OF_CONDUCT.md). Changes to these rules
are announced in [Discord's announcement channel](https://discord.com/channels/1022871757289422898/1235508903450775622).

## Communication

- **[Discord](https://discord.gg/hjUhu33uAn) is our official channel.** Join it before you start,
  and link your GitHub account through our Gitcord bot. Maintainers do not closely follow GitHub
  notifications.
- **Talk in public.** Use DMs or other channels only when privacy is really needed.
- **No DMs between mentors and candidates of funded programs** (e.g. GSoC), to avoid bias in
  selection. Mentors who are contacted privately should ignore the message or redirect it to a
  public channel; we recommend disabling DMs in your Discord privacy settings. Candidates who
  break this rule may become ineligible.
- **Use each channel for its purpose.** Post about a project in its own channel, or in a general
  channel if it has none.
- **Prefer writing over meetings.** Calls happen in our Discord meeting rooms
  ([public](https://discord.com/channels/1022871757289422898/1345795402682859561),
  [private 1](https://discord.com/channels/1022871757289422898/1502185840061841468),
  [private 2](https://discord.com/channels/1022871757289422898/1502186169293865040)). Create and
  start a Discord event for each call, and post a written summary afterwards (transcription bots
  are fine). Ask an admin to add recurring calls to the
  event calendar.
- Harassment leads to a ban.

## Issues

- Search existing issues first. Duplicates are closed.
- Use the issue templates: steps to reproduce, expected and actual behaviour, screenshots or logs.
- Report only problems you have confirmed yourself.

## Pull requests

Our ongoing projects differ in their approach to PRs: some accept PRs directly, some only for existing issues, some only from the
person assigned to the issue. Check the project's `README.md` or ask its maintainers.

1. **Small fixes** (typos, small bugs) can go straight to a PR. **For larger changes**, open or
   pick an issue, describe your approach and wait to be assigned. If an issue has had no assignee
   and no open PR for 2+ days, say on the issue that you are taking it, then start.
2. Fork and create a branch: `git checkout -b fix/short-description`.
3. Make one focused change.
4. Run it: build, lint, tests and a manual check.
5. Use [conventional commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`,
   `refactor:`, `test:`, `chore:`.
6. Rebase on the latest upstream `main`.
7. Fill in the **whole PR template**. PRs that ignore it may be closed without review.
8. CodeRabbit reviews every PR. Address each of its comments, or reply explaining why a
   suggestion does not apply, before asking a maintainer to review.
9. Announce the PR in the project's Discord channel.

**Do not gatekeep.** Work on one issue at a time and finish it, and let others work too. Say what
you plan to work on before you start, and coordinate with others in the same area. Instead of
opening a duplicate PR, help review and improve the existing one.

## Code style

Follow the project's style, linters and formatters (and its `AGENTS.md`, if any): clear names,
small functions, no dead code or stray debug logging, no needless complexity. If the project uses
pre-commit hooks, install them with `pre-commit install`, and re-stage the files they fix.

## Using AI

We encourage AI for coding, reviewing, research, writing and learning. Good AI-assisted work is
welcome. What matters is the quality of the result and that a person stands behind it.

- **You are responsible for what you submit**, whoever or whatever wrote it. Understand it and run it.
- **Say which AI tools you used and how**, in the PR template's section for it. This helps
  reviewers; it is not held against your PR.
- **Be honest about where ideas come from.** In discussions and proposals (e.g. GSoC), do not
  present AI output as your own thinking: "I asked an AI for options; it suggested A, B and C, and
  I think B is best because…" is fine.
- **Respect reviewers' time.** AI makes code cheap to write, not to review. Keep PRs small, explain
  why a change is needed, agree on the approach before large changes, and let AI review your
  changes before a person does. Keep messages short and in your own words rather than pasting
  long AI output.
- Low-effort, unreviewed or mass-produced issues, PRs and messages are closed, with or without AI,
  and repeated cases lead to a ban.
- Projects may add their own AI rules (`AI-UsagePolicy.md` or `AGENTS.md`).
- Agents can use AOSSIE's shared skills at [AOSSIE-Org/.skills](https://github.com/AOSSIE-Org/.skills).
  To avoid lock-in to paid services, see the [Local AI Setup guide](Guides/Local-AI-Setup.md).

AI is your tool. Do not become a mere relay between maintainers and an AI.

## Incubation

Small PRs to existing projects are not the only way to contribute, and with AI they are often not
the best one. We encourage you to build something whole and submit it to one of our incubator
repos: a novel prototype, or a new, ready-for-users version of one of our ongoing projects.

| Repo | For |
|------|-----|
| [Incubator-MobileApps](https://github.com/AOSSIE-Org/Incubator-MobileApps) | Android and iOS apps |
| [Incubator-ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps) | Installable, offline-capable web apps |
| [Incubator-DesktopApps](https://github.com/AOSSIE-Org/Incubator-DesktopApps) | Linux, macOS and Windows apps |
| [Incubator-Libraries](https://github.com/AOSSIE-Org/Incubator-Libraries) | Reusable libraries and packages |
| [Incubator-LLMs](https://github.com/AOSSIE-Org/Incubator-LLMs) | Language models, fine-tunes, datasets and evaluations |
| [Incubator-SmartContracts](https://github.com/AOSSIE-Org/Incubator-SmartContracts) | Smart contracts and their frontends |
| [Incubator-ResilientInfrastructure](https://github.com/AOSSIE-Org/Incubator-ResilientInfrastructure) | Infrastructure without single points of failure: federated, peer-to-peer, offline-first and self-hosted |
| [Incubator-Other](https://github.com/AOSSIE-Org/Incubator-Other) | Everything else |

Each contributor works in a folder of their own (`projects/<github-username>/<project-name>/`),
so you do not depend on anyone's review to make progress. Mentors help with planning, prompting,
choosing between options and polishing rather than with line-by-line code review. Submit projects
that are complete and polished, with screenshots, a video and the prompts you used; projects that
are merely generated are treated as spam. Build with our
[project requirements](ProjectRequirements.md) in mind from the first day. Each repo's `README.md` explains what it expects and
how to submit.

A folder of your own is not a reason to work in isolation. Share your plans and progress on Discord,
try out and comment on each other's projects, and join forces with people solving the same
problem. Seek feedback from users early, to check that they need your project and to decide what
to improve.

The essay [AI-Enhanced Software Development](Essays/AI-Enhanced-Software-Development.md) explains
why we are doing this, and [Project Statuses](ProjectStatuses.md) explains how incubating projects can
graduate into repos of their own.

PRs to our existing projects remain welcome when they fix a clear bug or add something people
really want. Do not ask an AI to search a codebase for things to change just to have PRs to open.

## Reviewing

Reviews from contributors are welcome. First ask whether the change is needed at all, then check
correctness, tests and docs. Maintainers remain responsible for what they merge, even if CodeRabbit
approved it.

## Reporting problems

If you see these rules being broken, tell a mentor, maintainer or admin. Do not confront the
person directly.
