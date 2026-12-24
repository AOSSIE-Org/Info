# Project Statuses

Roles are for people; statuses are for projects. Every AOSSIE project is in one of three stages.
We are flexible about starting projects and strict about which ones get their own repo and our
long-term maintenance.

| Status | What it means | Where it lives | How it gets there |
|--------|---------------|----------------|-------------------|
| [Incubating](#incubating) | A prototype or a new version of a project, being built and tried out | A folder in one of the `Incubator-...` repos | Anyone submits it |
| [Mature](#mature) | A project we commit to maintaining and getting users for | Its own repo in [AOSSIE-Org](https://github.com/AOSSIE-Org) | Graduates from incubation, by decision of the admins |
| [Archived](#archived) | A project we no longer maintain | Its own repo, archived (read-only) | Archived by the admins |

Admins decide on every change of status.

## Why

With AI, starting a project has become cheap, and projects pile up quickly. If we committed to
maintaining every project we start, we would spread ourselves too thin: projects would be left
without mentors, maintainers or contributors. Being very strict about which projects to start
would not solve this either: it needs long discussions before anyone can build anything, and it
crowds many contributors into the few projects we do have, where mentors and contributors drown
in pull requests and merge conflicts.

So we separate the two decisions. Starting a project is easy, and happens in the incubators.
Committing to a project for the long term is hard, and happens at graduation. By spreading
ourselves more thinly in the incubating stage, we can afford to focus on fewer projects in the
mature stage. The essay
[AI-Enhanced Software Development](Essays/AI-Enhanced-Software-Development.md) explains the
thinking behind the incubators.

## Incubating

A project in a folder of its own, `projects/<github-username>/<project-name>/`, in one of the
incubator repos:
[MobileApps](https://github.com/AOSSIE-Org/Incubator-MobileApps),
[ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps),
[DesktopApps](https://github.com/AOSSIE-Org/Incubator-DesktopApps),
[Libraries](https://github.com/AOSSIE-Org/Incubator-Libraries),
[LLMs](https://github.com/AOSSIE-Org/Incubator-LLMs),
[SmartContracts](https://github.com/AOSSIE-Org/Incubator-SmartContracts),
[ResilientInfrastructure](https://github.com/AOSSIE-Org/Incubator-ResilientInfrastructure),
[Other](https://github.com/AOSSIE-Org/Incubator-Other). It may be a novel prototype or a new,
better version of one of our ongoing or past projects.

Anyone may start one, without asking first: follow the README of the incubator repo. Projects must
still be finished and polished; merely generated projects are rejected as spam. Several
incubating projects may tackle the same problem, and the best one may graduate.

AOSSIE makes no promise to maintain, promote or keep developing an incubating project. Its author
keeps working on it as long as they like. Mentors help with planning, prompting and polishing
rather than with line-by-line code review. An incubating project that stops moving simply stays
where it is; it costs us little.

## Mature

A project that has graduated from incubation into a repo of its own in
[AOSSIE-Org](https://github.com/AOSSIE-Org). Mature projects are the ones we commit to: we
maintain them, mentor contributors on them, and work to get them adopted.

Because every mature project takes maintenance effort for years, graduation is rare and
deliberate. **To graduate, a project should:**

- be useful to real users, who use it, and be clearly better than the alternatives in some way
  that matters to them, including our other mature projects;
- meet our [project requirements](ProjectRequirements.md): every **Start** and **Release** item that
  applies to incubating projects, as shown in its `ProjectStatus.md`, with screenshots and a video
  in its README;
- follow AOSSIE's values: local-first where possible, users bring their own keys, a choice
  between providers;
- have at least one committed [maintainer](Roles.md#maintainer), and preferably a
  [mentor](Roles.md#mentor) as well, willing to look after it for the long term;
- be worth our long-term effort more than the mature projects it would compete with for
  maintainers, mentors and contributors.

These are minimum requirements; admins decide. To propose a graduation, the project's author or a
mentor posts on Discord with a link to the project and how it meets each point above. Admins
may ask for more work first. When a project graduates, the admins create its repo from
[Template-Repo](https://github.com/AOSSIE-Org/Template-Repo), and its author moves the project
there and then meets the "Mature only" requirements.

A mature project's repo follows the usual rules for pull requests in our
[contribution rules](CONTRIBUTING.md). New versions of a mature project may still be built in
the incubators and, if they are better, replace it.

## Archived

A project whose repo has been archived: it is read-only, and we no longer maintain it, mentor it
or accept contributions to it. Its code stays public, and anyone may fork it.

Admins archive a mature project when, for example, it has no active maintainer, it has become
obsolete, or a better project (often a new version from the incubators) has replaced it. Before
archiving, they announce it on Discord, so that its maintainers and contributors can object or
step up, and they close its open issues and pull requests with a comment.

Archiving is not a failure. Technology changes, and with AI it is often easier to build a new
project that does the same thing than to maintain an old one. An archived project can be brought
back: build a new version of it in the incubators, and it may graduate again.
