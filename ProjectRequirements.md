# Project Requirements

What a finished AOSSIE project looks like. The list applies to every project, whoever builds it and
whether or not a program such as GSoC funds it. Read it when you start, not when you are about to
finish: most items cost little on the first day and a lot at the end.

AI agents apply these requirements with the
[`aossie-project-standards`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/contributor/skills/aossie-project-standards)
skill, which explains how to meet them, and check them with
[`aossie-project-check`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/contributor/skills/aossie-project-check).

## How to read the tables

**Stage** says when a requirement should be met:

- **Start**: set it up as part of the first work on the project. For a beta release, a test
  deployment or a sample model, this means building the pipeline early and publishing the first
  usable version, not publishing on the first day.
- **Release**: before you invite users.
- **Launch**: when you tell the world, after the release.

**Mature only** marks requirements that need a repo of the project's own. They do not apply to
[incubating projects](ProjectStatuses.md#incubating), which live in a folder of a shared repo.

The sections "All projects" and "Launch" apply to every project. The others apply by type, and a
project can have several types: a web app with smart contracts follows both sections. If a
requirement makes no sense for your project, say so and give the reason in `ProjectStatus.md`.

## Tracking progress

Keep a `ProjectStatus.md` file in the project's root folder (for incubating projects, the
project's own folder). It lists each requirement by ID as met, not met, not applicable or needing a
person, with evidence such as a file, a link or a CI run. The `aossie-project-check` skill writes and
updates it. If a project has several repos, keep one file, in its main repo.

## All projects

### Branding

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| BRAND-01 | The project has a logo in SVG format. | Start | |
| BRAND-02 | The project has favicons and icons. | Start | |
| BRAND-03 | The project has a color palette. | Start | |
| BRAND-04 | The project has a typography. | Start | |
| BRAND-05 | A `Brand.md` file describes all of the above. | Start | |
| BRAND-06 | All of the above are in a `brand` folder. | Start | |

### Repo

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| REPO-01 | The README has no TODOs left. | Start | |
| REPO-02 | The README has no broken links. | Start | |
| REPO-03 | The README shows the project's logo. | Start | |
| REPO-04 | The README explains how to build, run and test the project. | Start | |
| REPO-05 | The README links to the project's own Discord channel, if it has one, and not only to our server. | Start | |
| REPO-06 | `AGENTS.md` has meaningful instructions, specific to the project. | Start | |
| REPO-07 | `MAINTAINERS.md` lists the project's maintainers and mentors. | Start | Yes |
| REPO-08 | `.coderabbit.yaml` is customized for the project. | Start | Yes |
| REPO-09 | The repo's "About" section on GitHub has a short description. | Start | Yes |
| REPO-10 | The "About" section links to the deployed project, its app store page or its landing page. | Start | Yes |
| REPO-11 | The "About" section has a comprehensive set of topics. | Start | Yes |
| REPO-12 | The Scorecard badges in the README work. | Start | Yes |
| REPO-13 | `BestPracticesChecklist.md` ([template](https://github.com/AOSSIE-Org/Template-Repo/blob/main/BestPracticesChecklist.md)) is filled in. | Start | Yes |
| REPO-14 | All red ("Must") items of `BestPracticesChecklist.md` are done. | Release | Yes |
| REPO-15 | All yellow ("Should") items of `BestPracticesChecklist.md` are done. | Release | Yes |

### Code and tests

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| CODE-01 | Values that someone may want to change are named and kept in configuration, and there are no unexplained literals. | Release | |
| CODE-02 | Building and running the project gives no warnings. | Release | |
| TEST-01 | A testing framework is configured. | Start | |
| TEST-02 | At least one test exists. | Start | |
| TEST-03 | A CI workflow runs the tests on every PR. | Start | Yes |
| TEST-04 | Unit tests and property tests cover more than 90% of the code. | Release | |
| TEST-05 | The tests are neither trivial nor tautological: they fail when the code is wrong. | Release | |

CODE-01 and CODE-02 are habits to keep from the first day; they are checked at release.

### Audits and security

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| AUDIT-01 | At least one peer has used every feature, inspected the code and reported the findings. | Release | |
| AUDIT-02 | The peer's audit report and your remediation report are in an `audit` folder. | Release | |
| SEC-01 | An AI security review was done with the [`security-review`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/contributor/skills/security-review) skill. | Release | |
| SEC-02 | Its findings were fixed or explained, with the [`security-remediation`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/contributor/skills/security-remediation) skill. | Release | |
| SEC-03 | The review and the remediation report are published in a `security-reviews` folder. | Release | |

For the peer audit, ask another contributor. They share the report on Discord first, unless it
reveals a vulnerability that users are exposed to; tell the maintainers about those privately. Once
you have dealt with the findings, your peer submits the audit report and you submit the remediation
report. The [`aossie-peer-audit`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/contributor/skills/aossie-peer-audit)
skill helps both of you.

## Web frontends and landing pages

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| WEB-01 | The favicon is set and renders correctly. | Start | |
| WEB-02 | All metadata and SEO content is filled in correctly. | Start | |
| WEB-03 | The title, description and logo show correctly when the URL is shared on Discord, X, LinkedIn and similar. | Start | |
| WEB-04 | The footer has AOSSIE's logo. | Start | |
| WEB-05 | A `sitemap.xml` lists the public pages. | Start | Yes |
| WEB-06 | The sitemap's URL was shared in our [sitemap thread](https://discord.com/channels/1022871757289422898/1557686659930267818). | Start | Yes |
| WEB-07 | `robots.txt` allows crawling, blocks PR previews (e.g. `Disallow: /pr-preview/`) and points to the sitemap. | Start | Yes |
| WEB-08 | The site is deployed to GitHub Pages. | Start | Yes |
| WEB-09 | The site is available at `<project>.aossie.org`. Ask the admins on Discord to set it up. | Start | Yes |
| WEB-10 | It has a [Social Share Button](https://github.com/AOSSIE-Org/SocialShareButton). | Release | |
| WEB-11 | It has a [Support Us Button](https://github.com/AOSSIE-Org/SupportUsButton), if the project's mentors agree. | Release | |

## Smart contracts

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| SC-01 | A test version is deployed, on a testnet or a mainnet. | Start | |
| SC-02 | `Deployments.md` documents every deployment, including test versions. | Start | |
| SC-03 | The final version was audited by peers. | Release | |
| SC-04 | The final version is deployed on all relevant mainnets. | Release | |

## Frontends for blockchain projects

In addition to the requirements for web frontends:

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| DAPP-01 | The project does not depend on WalletConnect, Reown or any other SaaS. | Start | |
| DAPP-02 | The footer links to Terms of Use that disclaim liability. | Release | |
| DAPP-03 | On the first visit, a modal shows the terms and asks the user to agree. | Release | |
| DAPP-04 | Users can connect to the deployed contracts and interact with them. | Release | |

## Mobile apps

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| MOB-01 | The splash screen shows AOSSIE's logo at the bottom. | Start | |
| MOB-02 | An APK can be downloaded from the repo's Releases page. | Start | Yes |
| MOB-03 | CI/CD generates releases automatically. | Start | Yes |
| MOB-04 | The submissions to the app stores have been started. | Start | Yes |
| MOB-05 | The app is published on Google Play. | Release | Yes |
| MOB-06 | The app is published on Apple's App Store. | Release | Yes |
| MOB-07 | The app is published on F-Droid. | Release | Yes |

## Desktop apps

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| DESK-01 | A beta or stable version can be downloaded from the repo's Releases page. | Start | Yes |
| DESK-02 | CI/CD generates releases automatically. | Start | Yes |
| DESK-03 | The [submission to Flathub](https://docs.flathub.org/docs/for-app-authors/submission) has been started. Write the manifest and the submission yourself: Flathub [forbids AI](https://docs.flathub.org/docs/for-app-authors/requirements) for both. | Start | Yes |
| DESK-04 | A stable version can be downloaded from the repo's Releases page. | Release | Yes |

## Libraries and packages

These are written for JavaScript packages. For other languages, use the language's own registry.

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| PKG-01 | CI/CD publishes releases automatically to npm, under AOSSIE's organization. | Release | Yes |
| PKG-02 | Packages can also be downloaded from the repo's Releases page, to rely less on npm. | Release | Yes |

## Servers

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| SRV-01 | A beta or stable version can be downloaded from the repo's Releases page. | Start | Yes |
| SRV-02 | CI/CD generates releases automatically. | Start | Yes |
| SRV-03 | A stable version can be downloaded from the repo's Releases page. | Release | Yes |
| SRV-04 | The README explains how to run the server at home and set up DNS so that anyone on the internet can reach it, with a static and with a dynamic IP address. | Release | |
| SRV-05 | The README explains how to deploy the server to Vercel, Heroku or similar services. | Release | |
| SRV-06 | The README explains how to deploy the server to a VPS. | Release | |

## Peer-to-peer nodes

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| P2P-01 | A beta or stable version can be downloaded from the repo's Releases page. | Start | Yes |
| P2P-02 | CI/CD generates releases automatically. | Start | Yes |
| P2P-03 | A stable version can be downloaded from the repo's Releases page. | Release | Yes |
| P2P-04 | An end-to-end test shows at least three nodes, on three machines in three different local networks, communicating effectively. | Release | |

## Language models

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| LLM-01 | A sample model made with the training pipeline can be downloaded from the repo's Releases page. | Start | Yes |
| LLM-02 | A sample model is on Hugging Face. | Start | |
| LLM-03 | A sample model is available through `ollama pull`. | Start | |
| LLM-04 | The final model can be downloaded from the repo's Releases page. | Release | Yes |
| LLM-05 | The final model is on Hugging Face. | Release | |
| LLM-06 | The final model is available through `ollama pull`. | Release | |

## Bots

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| BOT-01 | The bot is integrated in AOSSIE's Discord. Ask the admins there to add it. | Start | |

## Launch

The [`aossie-launch`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/contributor/skills/aossie-launch)
skill helps to prepare these. Follow our [social media guidelines](Brand/Brand.md#social-media-posts)
and [video guide](Guides/Videos.md).

| ID | Requirement | Stage | Mature only |
|----|-------------|-------|-------------|
| LAUNCH-01 | The project was shared with developers, clubs and organizations likely to use it. | Launch | |
| LAUNCH-02 | X and LinkedIn followers were invited to try the project and to star, fork or watch its repo. | Launch | |
| LAUNCH-03 | At least one blog post for end users is published on the blog of a community member. | Launch | |
| LAUNCH-04 | A video for end users is on AOSSIE's YouTube channel. | Launch | |
| LAUNCH-05 | The project was launched on Product Hunt. | Launch | |
| LAUNCH-06 | The project was posted on Hacker News. | Launch | |
| LAUNCH-07 | The project was announced on BetaList. | Launch | |
| LAUNCH-08 | The project was shared in r/SideProject. | Launch | |
| LAUNCH-09 | The launch was announced on X. | Launch | |
| LAUNCH-10 | The launch was announced on LinkedIn. | Launch | |
| LAUNCH-11 | Each announcement was shared on our Discord. | Launch | |

Follow each site's rules. You may ask our community to like and reshare posts on X and LinkedIn,
but **never ask anyone to upvote or comment on Hacker News**:
[its guidelines](https://news.ycombinator.com/newsguidelines.html) forbid it.

## Accounts

App stores, npm, Hugging Face, Ollama, YouTube and the `aossie.org` domain need AOSSIE's accounts.
Ask the admins on Discord, early: reviews by app stores can take weeks. Never ask for
passwords or keys to be sent to you, and never put them in a repo.
