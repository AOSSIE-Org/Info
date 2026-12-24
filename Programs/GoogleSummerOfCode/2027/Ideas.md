# AOSSIE's Ideas for Google Summer of Code 2027

**Do not spam our repos with unsolicited AI-generated issues and pull requests.**

Before choosing an idea, read our [contribution rules](../../../CONTRIBUTING.md), the essay
[AI-Enhanced Software Development](../../../Essays/AI-Enhanced-Software-Development.md),
[Project Statuses](../../../ProjectStatuses.md), our [GSoC rules](../GoogleSummerOfCode.md) and
[How to Choose What to Work On](../HowToChooseWhatToWorkOn.md).

Our themes and ideas are **not exhaustive**. We encourage you to conceive your own ideas, even
outside our themes. The list is also **not final**: we may keep adding ideas until the
application deadline. What matters is that your project is useful, complete and polished, and that
you can make the case for it. Discuss your idea in public on
[Discord](https://discord.gg/hjUhu33uAn).

Ideas come in two kinds, following our [project statuses](../../../ProjectStatuses.md):

- **Mature:** work on a project that has its own repo. Contribute pull requests to it during the
  application phase.
- **Incubating:** build a new project, or a new version of an existing one, in one of our
  incubator repos. Submit it during the application phase, following that repo's README.

## Themes of interest

These are the areas in which AOSSIE has been active and where we would most like to see new
projects.

| Theme | Goal |
|-------|------|
| Open Money | Research and develop open-source money |
| Economic and Financial Stability | Improve economic and financial stability in decentralized finance |
| Security | Make software, and smart contracts in particular, safer and easier to trust |
| AI-Powered Apps | Help people benefit from AI more easily |
| User-Empowering "Sunny" Tools | Let people do on their own devices what usually requires cloud services |
| Trust | Let people trust the people and sources of knowledge they rely on |
| Education | Help people learn |
| Sustainability | Protect the environment and raise awareness of our planet's nature |
| Communication | Build open, free and censorship-resistant communication infrastructure |
| Governance and Management | Ease community and team work |

## Ideas and your proposal

Most ideas below are small. Thanks to AI, some get completed by contributors already during the
application phase. Your proposal may therefore combine several ideas, or extend an idea beyond the
scope described here. Whatever you propose, it must aim to finish and polish everything you
build, and to get it adopted by users. Show us that you are a finisher already in the application phase.

## Ideas for mature projects

| # | Title | Description |
|---|-------|-------------|
| M1 | Better security review skills | Improve the [`security-review`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/contributor/skills/security-review) and [`security-remediation`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/contributor/skills/security-remediation) skills in [AOSSIE-Org/.skills](https://github.com/AOSSIE-Org/.skills), which our maintainers use to review code, smart contracts in particular. Make them find more real vulnerabilities, with fewer false positives, and fix them well. In each pull request, explain in your own words why the change is an improvement and how you measured it (e.g. on contracts with known vulnerabilities), and include the transcript of your AI session. |
| M2 | Security of our smart contracts | Find and fix security issues in the smart contracts of mature projects of the [Stability Nexus](https://github.com/StabilityNexus/) (an organization that supports AOSSIE). Anyone can ask an AI to list possible issues; we want contributors who understand the code, decide which issues are real and critical, discuss fixes with us, and submit fixes with tests that prove them. A few important findings are worth more than many minor ones. |
| M3 | Secure and minimal CI/CD | Review the GitHub workflows of our repos and of our shared [`.github`](https://github.com/AOSSIE-Org/.github) and [Template-Repo](https://github.com/AOSSIE-Org/Template-Repo), and make them more secure (e.g. permissions, untrusted input, `pull_request_target`, pinned actions) while keeping them few, fast and focused on what matters. Propose only changes you know are worth it: discuss them on Discord before opening pull requests, and do not forward lists of AI suggestions. |

## Ideas for incubating projects

| # | Title | Description |
|---|-------|-------------|
| I1 | LLM-powered web app | Build a web app that uses an LLM to do a task you care about, in a way that is better than prompting an LLM directly: it holds a complex prompt that users could not, or would not want to, write; it post-processes the output (formats, charts, ...); it lets users click, drag or draw instead of typing; or it saves many users from repeating the same work. Submit it to [Incubator-ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps). It must be a client-side app deployed to GitHub Pages, with no server, and let users choose between a browser-based model, a local model (e.g. Ollama) and a cloud model with their own key. It must be minimal, intuitive and polished: logo and favicon, SEO, terms of use and privacy pages, a footer about the project and AOSSIE, share and donate buttons, and a good README. In your proposal, say what you will do in the coding period once the app is complete. |
| I2 | Smart-contract analysis for end users | Most users cannot read smart contracts and must rely on audits, which are expensive and have become gatekeepers. Build an app that lets users point their own AI at a contract (a repo, or a deployed contract in a block explorer) and get a clear analysis of what it does and of its risks, before they use it. Submit it to [Incubator-ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps): a client-side app deployed to GitHub Pages, with no server, where users bring their own key or use a local or browser-based model. It may come with skills that help general users analyse contracts with their own AI agents. |
| I3 | Projects on Australian government data | Australian governments publish a wealth of open data: the national portal [data.gov.au](https://data.gov.au), the [ABS Data API](https://www.abs.gov.au/about/data-services/data-explorer/data-api-user-guide) (census, economy, society), the [Bureau of Meteorology](https://www.bom.gov.au/climate/data/) (weather, climate, water), [Geoscience Australia](https://www.ga.gov.au) and its [Digital Atlas of Australia](https://digital.atlas.gov.au), the [AIHW](https://www.aihw.gov.au) (health and welfare), the National Library's [Trove](https://trove.nla.gov.au), and state portals such as [Data.NSW](https://data.nsw.gov.au), [DataVic](https://discover.data.vic.gov.au) and [Queensland's](https://www.data.qld.gov.au). Build a novel project that uses some of this data in a relevant and useful way, beyond what the publishers already offer: e.g. it answers a question people actually have, combines datasets that are rarely seen together, or turns raw tables into something non-experts can act on. In your proposal, say who will use it and why existing tools do not serve them. Respect each dataset's licence (most are CC BY, which requires attribution), and do not use government logos or imply official endorsement. Submit it to the incubator that fits it, e.g. [Incubator-ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps) for a client-side app deployed to GitHub Pages. |
| I4 | Projects for Australian not-for-profits | Australia has tens of thousands of not-for-profits, most of them small, run by volunteers and with little money for software. You can find them in the [ACNC Charity Register](https://www.acnc.gov.au/charity/charities) (also available as [open data](https://data.gov.au/data/dataset/acnc-register), with each charity's purposes, beneficiaries and size), [My Community Directory](https://www.mycommunitydirectory.com.au), [Ask Izzy](https://askizzy.org.au) and [GoVolunteer](https://govolunteer.com.au). Find a need that many of them share (e.g. managing volunteers, members, donations, events or grant reports) and that existing software meets poorly or at a price they cannot pay, and build a novel open-source project that addresses it. Ideally, talk to some of these organisations: in your proposal, say what they need and how your project will be adopted. Do not use the names, logos or other trademarks of these organisations or directories in your project without their written permission. Submit it to the incubator that fits it, e.g. [Incubator-ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps). |

Mentors: to add an idea, open a pull request that adds a row to the bottom of one of the tables above, and tell
the admins on Discord. Admins may change or remove ideas.
