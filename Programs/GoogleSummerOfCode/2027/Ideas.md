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
| M1 | Better security review skills | Improve the [`security-review`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/maintainer/skills/security-review) and [`security-remediation`](https://github.com/AOSSIE-Org/.skills/tree/main/plugins/maintainer/skills/security-remediation) skills in [AOSSIE-Org/.skills](https://github.com/AOSSIE-Org/.skills), which our maintainers use to review code, smart contracts in particular. Make them find more real vulnerabilities, with fewer false positives, and fix them well. In each pull request, explain in your own words why the change is an improvement and how you measured it (e.g. on contracts with known vulnerabilities), and include the transcript of your AI session. |
| M2 | Security of our smart contracts | Find and fix security issues in the smart contracts of mature projects of the [Stability Nexus](https://github.com/StabilityNexus/) (an organization that supports AOSSIE). Anyone can ask an AI to list possible issues; we want contributors who understand the code, decide which issues are real and critical, discuss fixes with us, and submit fixes with tests that prove them. A few important findings are worth more than many minor ones. |
| M3 | Secure and minimal CI/CD | Review the GitHub workflows of our repos and of our shared [`.github`](https://github.com/AOSSIE-Org/.github) and [Template-Repo](https://github.com/AOSSIE-Org/Template-Repo), and make them more secure (e.g. permissions, untrusted input, `pull_request_target`, pinned actions) while keeping them few, fast and focused on what matters. Propose only changes you know are worth it: discuss them on Discord before opening pull requests, and do not forward lists of AI suggestions. |

## Ideas for incubating projects

| # | Title | Description |
|---|-------|-------------|
| I1 | LLM-powered web app | Build a web app that uses an LLM to do a task you care about, in a way that is better than prompting an LLM directly: it holds a complex prompt that users could not, or would not want to, write; it post-processes the output (formats, charts, ...); it lets users click, drag or draw instead of typing; or it saves many users from repeating the same work. Submit it to [Incubator-ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps). It must be a client-side app deployed to GitHub Pages, with no server, and let users choose between a browser-based model, a local model (e.g. Ollama) and a cloud model with their own key. It must be minimal, intuitive and polished: logo and favicon, SEO, terms of use and privacy pages, a footer about the project and AOSSIE, share and donate buttons, and a good README. In your proposal, say what you will do in the coding period once the app is complete. |
| I2 | Smart-contract analysis for end users | Most users cannot read smart contracts and must rely on audits, which are expensive and have become gatekeepers. Build an app that lets users point their own AI at a contract (a repo, or a deployed contract in a block explorer) and get a clear analysis of what it does and of its risks, before they use it. Submit it to [Incubator-ProgressiveWebApps](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps): a client-side app deployed to GitHub Pages, with no server, where users bring their own key or use a local or browser-based model. It may come with skills that help general users analyse contracts with their own AI agents. |

Mentors: to add an idea, open a pull request that adds a row to the bottom of one of the tables above, and tell
the admins on Discord. Admins may change or remove ideas.
