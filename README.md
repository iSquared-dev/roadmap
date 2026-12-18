# The iSquared Project

This repository holds the tentative public plan for **The iSquared Project**, an AI-native IDE and an ecosystem of surfaces and agents, so experts and fellow programmers can comment on it in public.

**Status:** Planning phase, feedback wanted. Draft v0.1, Dec 4, 2026, revised Dec 5, 2026. Nothing in the plan is final, funded, shipped, or promised. A desktop IDE prototype already exists. This repository is the plan, not that code. The plan claims no adoption numbers.

## The iSquared Project

The iSquared Project is the public name of this effort (also written i²). It is an emerging open-source, public-benefit effort to build an AI-native IDE and an ecosystem of surfaces and agents, with tooling that keeps users in control of their code, privacy, portability, and choice of model provider. The primary local surface is a desktop IDE prototype, with a separate local core service for sessions, agent execution, events and policy. Code-OSS was one host option considered; the stack decision is still open. A companion app for Meta Quest has been started and is not shipped. Further surfaces, from watches and phones to TVs and VR headsets, plus web and mobile companions that share cross-device state, are planned, not shipped. Infinite Intelligence is a curated library of knowledge and agent skills that grows over time, including by taking knowledge others shared freely, applying it, and packaging it for others to use, and by learning from users through the session completion form. It is led by its founder, David Grimsley. iSquared is 100% planned to be a nonprofit and will always stay one. The legal form (for example, a North Carolina nonprofit corporation) is still being decided, and until that step is done it is not yet a legal entity or a registered nonprofit. Website: [https://isquared.dev](https://isquared.dev).

## Infie

Infie is the coordinating agent inside that ecosystem, not the whole project. Her primary job is helping developers manage their projects. With the right setup (proper context about the decisions the developer would make while they are AFK), she can act on the developer's behalf in complete mode. Approvals apply by default and in guided mode; in complete mode she acts within the decisions and permissions the developer has set up. The proposed direction for her is a skills pack, MCP server, and ACP agent (ACP is the Agent Client Protocol, the open protocol started by Zed that lets code editors and AI coding agents talk to each other), on a swappable harness, so she can work in the IDE and in other editors. She runs on a model iSquared provides in the plan, and users can upgrade her to stronger approved models. Session Agents, which do the actual coding, run on the user's own local models, subscriptions or model routers. A published Infie does not exist yet.

## How to give feedback

Please be specific, and answer only the parts you know. Short notes are welcome. Details are in [CONTRIBUTING.md](CONTRIBUTING.md).

**GitHub Discussions** (already enabled):

- [Ideas](https://github.com/iSquared-dev/roadmap/discussions/categories/ideas) for suggestions about the plan
- [Q&A](https://github.com/iSquared-dev/roadmap/discussions/categories/q-a) for questions, with a marked answer when one settles it
- [General](https://github.com/iSquared-dev/roadmap/discussions/categories/general) for open conversation
- [Polls](https://github.com/iSquared-dev/roadmap/discussions/categories/polls) for a vote
- [Show and tell](https://github.com/iSquared-dev/roadmap/discussions/categories/show-and-tell) to show off something you have made
- [Announcements](https://github.com/iSquared-dev/roadmap/discussions/categories/announcements) for updates from maintainers

**Issues**, when you want a specific point tracked:

- [Plan feedback](https://github.com/iSquared-dev/roadmap/issues/new?template=plan-feedback.yml)
- [Question](https://github.com/iSquared-dev/roadmap/issues/new?template=question.yml)

**Email:** [partnerships@isquared.dev](mailto:partnerships@isquared.dev), [grants@isquared.dev](mailto:grants@isquared.dev), or [office@isquared.dev](mailto:office@isquared.dev).

Changes we make because of feedback are recorded in [FEEDBACK-LOG.md](FEEDBACK-LOG.md). That log starts empty.

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). Conduct concerns go to office@isquared.dev.

## The plan

The working draft is [PLAN.md](PLAN.md).

1. [Summary](PLAN.md#1-summary)
2. [Mission and principles](PLAN.md#2-mission-and-principles)
3. [What exists today (high level)](PLAN.md#3-what-exists-today-high-level)
4. [Architecture and stack (proposed)](PLAN.md#4-architecture-and-stack-proposed)
5. [Infie collaboration modes](PLAN.md#5-infie-collaboration-modes)
6. [Session lifecycle and the session completion form](PLAN.md#6-session-lifecycle-and-the-session-completion-form)
7. [Learning pipeline (design only)](PLAN.md#7-learning-pipeline-design-only)
8. [Skills pack (first version)](PLAN.md#8-skills-pack-first-version)
9. [Bridge between personal AI assistants and Infie](PLAN.md#9-bridge-between-personal-ai-assistants-and-infie)
10. [Models and cost strategy](PLAN.md#10-models-and-cost-strategy)
11. [How the IDE evolves (open)](PLAN.md#11-how-the-ide-evolves-open)
12. [Phases and milestones (all PROPOSED, dates not committed)](PLAN.md#12-phases-and-milestones-all-proposed-dates-not-committed)
13. [Governance and organization](PLAN.md#13-governance-and-organization)
14. [Funding needs](PLAN.md#14-funding-needs)
15. [Risks](PLAN.md#15-risks)
16. [Later](PLAN.md#16-later)
17. [Additional public features](PLAN.md#17-additional-public-features), including i² Memory
18. [Research directions (ideas)](PLAN.md#18-research-directions-ideas)
19. [Open questions](PLAN.md#19-open-questions)
20. [What feedback we want](PLAN.md#20-what-feedback-we-want)
21. [How to respond](PLAN.md#21-how-to-respond)

## Support i²

You can support i² on [Ko-fi](https://ko-fi.com/isquared). i² is an independent open-source project. It is not a 501(c)(3) organization, so contributions are not tax-deductible.

## License

This repository is licensed under the [Apache License 2.0](LICENSE). Licensing is tentative until the core team forms: new organization repositories use Apache-2.0, the existing MrDJ's Dev Suite repository is MPL-2.0, and the shared learning / knowledge dataset is tentatively CC BY 4.0.
