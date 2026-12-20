# The iSquared Project: Tentative Plan v0.1 (for feedback)

**Status:** Draft v0.1, Dec 4, 2026, revised Dec 5, 2026 after the founder's review (US Eastern). Planning phase. Nothing here is final, funded, shipped or promised. This is a working draft that we want experts and fellow programmers to correct, challenge and improve. Please be blunt.

Maintainer: David Grimsley (founder).

## 1. Summary

- **The iSquared Project** is the public name of this effort (also written i²; site: isquared.dev). It is an emerging open-source, public-benefit effort to build an AI-native IDE and an ecosystem of surfaces and agents. The tooling should keep users in control of their code, privacy, portability and choice of model provider. The primary local surface is a desktop IDE. A prototype already exists (see section 3). Further surfaces are planned, not shipped (see section 4).
- **Always a nonprofit:** iSquared is 100% planned to be a nonprofit, and it will always stay a nonprofit. That is settled. What is still being decided is the legal form it takes (for example, a North Carolina nonprofit corporation, possibly with a fiscal sponsor first; see section 13). Until that legal step is done, iSquared is not yet a registered nonprofit and does not claim to be one.
- **Infie** is one part of that ecosystem: the coordinating agent whose primary job is helping developers manage their projects. She is not the whole project. With the right setup (proper context about the decisions the developer would make while they are AFK), Infie in complete mode can act on the developer's behalf. Approvals apply by default and in guided mode. In complete mode she acts within the decisions and permissions the developer has set up.
- **Infinite Intelligence** is a curated library of knowledge and agent skills that grows over time. It grows by taking knowledge others shared freely, applying it, and packaging it for others to use, and by learning from the people who use iSquared. The session completion form and the shared learning pipeline are the main way users add to it: what Infie and the Session Agents got right or wrong goes back to the library, not into anyone's codebase. Users can also submit tutorials, widgets and games to it.
- **The free-access model:** useful free access for open-source contributors is paid for with a structured **session completion form** at the end of each session. On the free tier, that form is required. The requirement is enforced by a limited number of free sessions. An optional auto-submit setting can send the form with little interruption, so it barely gets in the user's way. Paid users may skip the form and keep their work private by default. Any shared learning payload is previewed and explicitly approved by the user first. Raw conversations, secrets, credentials and repository contents never go into shared learning. Pricing and feature lists shown in the IDE prototype are placeholders, not a final offering.
- **Proposed technical direction:** use ACP (Agent Client Protocol, the open protocol started by Zed that lets code editors and AI coding agents talk to each other) as an interoperability seam with other editors. Build Infie as a **skills pack + MCP server + ACP agent**, on top of a swappable agent harness (Cline SDK first). Models follow two rules (section 10): Infie and other iSquared agents run on a model iSquared provides in the plan, with a minimum quality bar and an approved list users can upgrade from; Session Agents, the agents that do the actual coding, run on the user's own local models, subscriptions or model routers, and iSquared is not a middleman for them. Code-OSS was one host option considered for the desktop IDE; the stack decision is still open (section 11).
- **i² Memory (Dec 14, 2026):** i² will host user memory and project memory free for everyone. Notes are plain Markdown that also opens in Obsidian. i² does not bundle or build on the Obsidian app. It is usable from the i² IDE and from other coding agents through a connector, plus a generated AGENTS.md. It grows out of the second-brain idea in section 17. A paid sharing and teams layer is a suggestion. The protocol is an open decision. Proposed milestones start in early January 2027 (sections 12 and 17).
- **Proposed year-end goal (27 days):** no new product code is required before January 1. The goal is a solid, expert-shaped plan from start to finish. If any building happens, the targets are the collaboration-mode foundation (guided and complete), a draft session completion form schema, and a first skills pack.
- **Not decided:** the legal form of the nonprofit (a North Carolina nonprofit corporation is one option; nonprofit status itself is decided), how the IDE prototype evolves (the stack decision is still open), which model Infie runs on by default and where the minimum model bar sits, confirmation of the tentative license map when the core team forms, funding, and the i² Memory protocol (section 17).

## 2. Mission and principles

**Proposed mission:** help people learn, create and maintain software through accessible, open-source, AI-assisted developer tooling that preserves user control, privacy, portability and provider choice.

**Principles we intend to hold to (feedback welcome on every one):**

1. Free useful access for open-source contributors, in exchange for a completed session completion form. The form is required on the free tier, and a limited number of free sessions is what enforces it. An optional auto-submit setting can send the form with little interruption. The form is the core of the model, not an add-on. Pricing and feature lists in the prototype are placeholders.
2. Paid users can skip the form and keep work private by default.
3. Guided mode is Infie's default collaboration mode: she inspects, explains, plans, collects evidence and proposes. Approvals apply by default and in guided mode, so applying a plan, merging, publishing or sharing learning data requires explicit human approval there. Complete mode is the other named mode: she acts within the decisions and permissions the developer has set up. Personality or branding never adds authority.
4. Nothing is shared without a preview and explicit approval. No raw conversations, secrets, credentials or repository content in shared learning.
5. Local and hosted AI both supported. No mandatory vendor lock-in. Session Agents use the user's own models (local, subscription or a model router); iSquared does not resell or broker those models.
6. Be honest about what is planned versus shipped.
7. Open standards over proprietary glue (Agent Skills, MCP, AGENTS.md, ACP).
8. iSquared is and will always stay a nonprofit. Paid plans, donors and grants exist to keep it running, not to make a profit.

## 3. What exists today (high level)

- A public, open-source foundation called **MrDJ's Dev Suite (MDS)** (github.com/DavidJGrimsley/mrdj-dev-suite, MPL-2.0). Per its public README it is an Expo-oriented developer tooling foundation with project health checks ("Doctor"), a CLI, onboarding, a project generator, a reusable library, a knowledge package, an MCP server, and agent integrations for VS Code, Codex and Claude Code. Its pull request workflow is deliberately conservative (dry-run by default); we do not claim autonomous merging.
- A desktop IDE prototype, the primary local surface, with a separate local core service for sessions, agent execution, events and policy. Work is organized as Home, Project, Session, Pull request/review, and Completion/learning. It is an early prototype. Its built-in tutorials (Meet Infie, Project & Session Flow, Widgets & Whatnot, Generate a new project with Jenny, and Import project) show the intended experience, using demo data and simulated sign-ins. Code-OSS was one host option considered; the stack decision is still open (section 11). A small group of invited testers has used it. We are not claiming adoption numbers.
- A companion app for Meta Quest (VR) has been started. It is not shipped.
- A planning direction for Infie, the project-management agent, with a small set of cooperating roles. MDS also includes an unpublished MDS Coordinator agent skill (mds-coordinator) for Cline, which the founder has used, together with Jam Session skills, to run a makeshift Infie for testing (section 10). Guided mode and complete mode are her collaboration modes, described in this document at the concept level only.
- A new, mostly empty public GitHub organization (github.com/iSquared-dev) and the domain isquared.dev. Mail and a one-page site are being set up.

Not yet existing: a published Infie, a finished completion-form schema, a skills pack, a funded budget, a legal entity, or hosted i² Memory.

## 4. Architecture and stack (proposed)

Principle: the desktop IDE is the primary local surface. Infie is a coordinator and a set of skills sitting on open standards, over a swappable harness. Infie and other iSquared agents run on models that meet an iSquared quality bar; Session Agents run on the user's own models (section 10). We do not want to write a new agent harness.

**Status labels:** **Decided** means the founder has settled it or it already exists in MDS or the prototype. **Tentative** means it is the current direction and could still change. **Candidate** means it is being considered, nothing more. Nothing in these tables is a partnership or endorsement.

**Core standards and agent runtime**

| Package or integration | Role | Status | Why / source |
| --- | --- | --- | --- |
| Agent Skills (SKILL.md folders; name and description frontmatter; short bodies with detail in references) | Skills format for Infie, Jenny and Session Agents | Decided | Open standard now stewarded by the Linux Foundation's Agentic AI Foundation; MDS already ships skills in this format |
| MCP (Model Context Protocol) | Tools and data. MDS already ships an MCP server; the tutorials describe an iSquared MCP and tools that Infie, Session Agents and outside agents all work through | Decided (MDS server exists); iSquared MCP tentative | Widest tool compatibility |
| AGENTS.md | Repo instructions, as a short router to docs. i² Memory includes a generated AGENTS.md (section 17) | Tentative | Cheap, agent-agnostic |
| ACP (Agent Client Protocol, the open protocol started by Zed that lets code editors and AI coding agents talk to each other) | Editor seam: ship Infie as an ACP agent so she can run in the desktop IDE and in other editors | Tentative | The IDE already exists; this is not a decision to postpone having one |
| Cline SDK (`@cline/sdk`, Apache-2.0) | First agent harness, behind a provider-neutral adapter | Decided (first harness) | Documented direction in the project memory; the adapter keeps it swappable |
| Second harness: pi, OpenCode, goose, or Hermes Agent over ACP | Proves the adapter really is neutral | Candidate | Two harnesses is the best test of neutrality |
| MDS Coordinator skill (`mds-coordinator`, for Cline) | Coordination skill for workspaces, worktrees, handoffs and PRs; a starting point for Infie's coordinator skills | Tentative (exists in MDS, manual and unpublished) | Used in the founder's makeshift-Infie tests (section 10) |
| Jam Session (Jamon Holmgren's multi-agent CLI and its skills) | Patterns for agent panels, contrarian review and worksheets | Candidate | Used in the founder's makeshift-Infie tests. Its repository had no license file when we checked, so we would ask before reusing anything |
| i² Core | Separate local service for sessions, agent execution, events and policy; coordinates tasks, Sessions and Session Agents | Tentative | Described in the project memory and the prototype tutorial |

**Models (details in section 10)**

| Package or integration | Role | Status | Why / source |
| --- | --- | --- | --- |
| iSquared-hosted model for Infie (the tutorial describes an open-weight model plus a decision model, with deterministic actions for UI and project state) | Default brain for Infie and other iSquared agents, included in the plan | Tentative (no model chosen) | Meet Infie tutorial, Models step |
| Approved model list above a minimum quality bar | Lets users upgrade Infie and Jenny to stronger local or frontier models | Tentative | Meet Infie tutorial: "so long as the model meets the minimum requirements" |
| User sign-ins for Session Agent models: Claude, ChatGPT, Grok, Gemini, Cline, and local models | Session Agents (the agents that do the coding) run on the user's own models, in any combination | Tentative (simulated in the prototype) | Meet Infie tutorial, Models step |
| Model routers such as OpenRouter, and similar services | Another way users can supply Session Agent models | Candidate | Founder's Dec 5 review |
| Open-weight local models (candidates include Qwen, including `qwen3-coder:30b`, which the MDS Coordinator skill recommends for routine coordination; Hermes 4.x; gpt-oss) | Local and offline use; structured JSON for completion forms | Candidate | Licenses and quality to be re-verified |

**Project memory and files**

| Package or integration | Role | Status | Why / source |
| --- | --- | --- | --- |
| The project folder (`project/` with info.md, todo.md, style.md and guidelines.md) | Canonical, human-readable project memory that every Session Agent sees; Infie keeps it in sync and free of contradictions. Hosted project memory uses this concept (section 17) | Decided (exists in MDS onboarding and the prototype) | Project & Session Flow tutorial; MDS creates these four files today |
| i² Workspace (project folder beside a main line and isolated local workspace(s) per Session, e.g., Git worktrees, Perforce/Diversion workspaces) | Keeps project, Sessions and files organized and light on disk | Decided (in the prototype); layout RFC open | Project & Session Flow tutorial; Discussion #8 |
| Plain Markdown notes (Obsidian-compatible) | File format for hosted user memory and project memory (section 17). The files also open in Obsidian. i² does not bundle or build on the Obsidian app | Decided (Dec 14, 2026) | Grows out of the second-brain idea. The Dec 5 review named the Obsidian app as a candidate home for the project folder |
| Git-versioned Markdown memory plus a local full-text index (for example SQLite) | Per-project memory on the user's machine; shared learning goes to a separate dataset repository | Tentative (index candidate) | Portable, inspectable, user-owned. Hosted i² Memory is a separate decision (section 17); its versioning is part of the open protocol question |
| Learning pipeline: completion form, validate, redact, preview, approve, export | Feeds the Infinite Intelligence library (section 7) | Decided (form required on the free tier); pipeline design tentative | Matches the free-access model and approval rules |

**Version control, collaboration and backend**

| Package or integration | Role | Status | Why / source |
| --- | --- | --- | --- |
| Git (and worktrees) | Version control; Infie manages isolated local workspace(s) per Session (Git worktrees when using Git; see Perforce/Diversion below) | Decided (for Git users) | MDS and the tutorials; Git is optional—other VCS backends are candidates |
| GitHub | Sign-in, pull requests and review, and GitHub issues flowing into todo.md | Decided (MDS GitHub workflows exist); issue import tentative | Meet Infie and Project & Session Flow tutorials |
| Perforce and Diversion | Other version control systems Infie works with; Git is optional for users | Candidate | Named in the Meet Infie tutorial |
| i² Sync and the website | Optional; lets teammates work with the project without Git or the IDE, with the user controlling what is shared | Tentative | Project & Session Flow tutorial |
| Supabase | Auth and database for iSquared's shared services | Tentative (founder's preferred choice, Dec 5) | No production project created yet |
| Drizzle, or the Supabase MCP server | Database tooling | Candidate | Founder's Dec 5 review; not chosen |

**App frameworks, tools and surfaces**

| Package or integration | Role | Status | Why / source |
| --- | --- | --- | --- |
| Expo and React Native | MDS's foundation; one of Jenny's framework choices | Decided (MDS); Jenny option tentative | Generate a new project tutorial offers Exact and Expo React Native |
| Exact (Expo's Rust app framework) | Framework used in the demo prototype; one of Jenny's framework choices; one host option for the IDE | Tentative (demo framework); host option open | Very young, described as pre-alpha by its authors |
| MDS packages: Doctor, CLI, onboarding and project generator, Library, knowledge package, MCP server | The delivered foundation iSquared grows from; the Library widget suggests screens, flows, components and packages that fit a project | Decided (exist in MDS) | MDS public README |
| Built-in simulators and emulators | Session Agents check their own work; users preview it | Tentative | Project & Session Flow tutorial |
| Developer environment updates (for example Node.js and Python) and nightly agent-skill updates | Infie keeps the toolchain and skills current, with the user's consent | Tentative | Meet Infie tutorial |
| Controllers and voice (keyboard and mouse, gamepad, joystick and programmable keypad; voice) | Alternative ways to drive the IDE | Tentative | Meet Infie tutorial; section 16 |
| Music streaming services | Optional connection for the music widget | Candidate | Meet Infie tutorial |
| Desktop IDE host: Code-OSS, Exact or Zed | What the desktop IDE is built on | Open (section 11) | The prototype is not built on Code-OSS |

**Roles (concept level):** a coordinator (Infie), session agents that do implementation, an independent read-only verifier that gathers evidence, and optional reviewers or short-lived scouts. The system, not the model, owns roles and permissions.

**Surfaces:** The desktop IDE prototype and its local core service exist today and are the primary local surface. A Meta Quest companion has been started and is not shipped. Planned, not shipped: surfaces from watches and phones to TVs and VR headsets, plus web and mobile companions that share cross-device state. ACP is the proposed seam with other editors.

**Design notes we want challenged:** whether MCP plus ACP plus skills is enough of a seam between the IDE and other editors; whether the permission model should live in the harness adapter or in a separate policy service; how to test that a harness swap does not change behavior.

## 5. Infie collaboration modes

Guided mode and complete mode are Infie's collaboration modes. Guided mode is the default. More modes may follow, after guided mode is solid and the permission model has been reviewed by outside people.

Approvals apply by default and in guided mode. In complete mode, with the right setup (proper context about the decisions the developer would make while they are AFK), she can act on the developer's behalf, within the decisions and permissions the developer has set up.

- In guided mode, Infie may: read the project, explain it, ask clarifying questions, produce a plan, collect evidence (test results, diffs, logs), and propose work.
- In guided mode, Infie may not, without an explicit human approval at that moment: apply a plan, change files, open or merge a pull request, publish anything, or share any learning data.
- Every proposed action is shown with the evidence behind it and what will change.
- Approvals are scoped (one action, not a standing grant) and logged locally.

## 6. Session lifecycle and the session completion form

The IDE prototype organizes work as Home, Project, Session, Pull request/review, and Completion/learning. A merged pull request alone is not "completion"; the completion form closes the loop.

**Sessions and isolated workspaces (tentative):** Every i² Session gets at least one isolated local workspace (for example a Git worktree, a Perforce client workspace/stream, a Diversion workspace, or an equivalent VCS checkout), separated from the main line, with support for multiple parallel workspaces inside one Session when the work splits across subtasks. Multi-repo features share a Session across the participating i² projects. Infie owns workspace reconciliation and local cleanup once a Session closes. The local folder layout, including path-length tradeoffs on Windows and with Unreal Engine, is an open RFC: [RFC: Sessions, isolated workspaces (Git worktrees / Perforce / Diversion), and local folder layout](https://github.com/iSquared-dev/roadmap/discussions/8).

**Session completion form: what we think it should capture (draft, to be a versioned JSON Schema):**

- Goal of the session in one or two sentences, and whether it was met.
- Outcome summary: what changed, at the level of "feature", "fix", "refactor", "docs", "tests".
- Evidence: whether tests ran and passed, whether the verifier agrees.
- What the human had to correct or override, and why.
- What the agent was good or bad at here (structured tags plus short free text).
- Suggested improvement to a skill, doc or workflow.
- Consent choices: what, if anything, may be shared.

**Rules:** the form is drafted locally from the diff, test results and a session worksheet, then edited by the user. It follows a versioned schema and is validated in code (not only by a model). It never contains raw conversation text, secrets, credentials, or repository contents. On the free tier, the form is required, and a limited number of free sessions is what enforces that requirement. An optional auto-submit setting can send the form with little interruption. Pricing and feature lists shown in the prototype are placeholders, not a final offering.

**Open design problems:** how detailed is too detailed (burden versus value); how to stop people from filling forms with junk to get free access; whether quality of a form affects access; accessibility for people who write less; how to handle minors and personal data; who owns the contributed forms and under what license (tentatively CC BY 4.0 until the core team forms; legal review still expected).

## 7. Learning pipeline (design only)

This pipeline is one of the ways the Infinite Intelligence library grows. Corrections and lessons go back to iSquared, not into anyone's codebase.

1. Capture locally at session end (drafted by the verifier from diff, tests and worksheet; edited by the user).
2. Validate against the versioned schema.
3. Redact: local secret and personal-data scan before anything is shown. Any hit blocks sharing.
4. Preview and approve: the user sees exactly what would be shared. No approval, no upload.
5. Store: project memory stays local and versioned; the shared set goes to a separate dataset repository.
6. Distill: humans review proposed skill and doc changes derived from the shared set through pull requests, so skills improve without silent self-modification.
7. Publish: an open dataset under CC BY 4.0 (tentative until the core team forms). Counsel should check consent wording, contributor terms and personal-data issues before anything is published. This is not legal advice.

## 8. Skills pack (first version)

This is the first skills pack for the agents, starting with Infie. It is not the IDE. A small, high-quality set is better than a large one. Proposed first candidates, all as Agent Skills:

- **Orient:** summarize a repository, its conventions and its health.
- **Plan:** turn a request into a staged plan with acceptance checks.
- **Worksheet:** keep a running record of decisions and evidence during a session.
- **Verify:** independent read-only check of claims against tests and diffs.
- **Review:** structured review with distinct reviewer perspectives, including a contrarian pass.
- **Complete:** produce the session completion form draft and run redaction.
- **Hand off:** pass a task to, or receive a task from, another agent (see section 9).

We want to study existing public skill collections and multi-agent patterns for good practice, respect their licenses, and credit sources. We will not copy anything that has no license.

## 9. Bridge between personal AI assistants and Infie

**Idea:** a two-way street between Infie and a person's own AI assistant. Infie can hand tasks to that assistant, and the assistant can hand tasks to Infie. Assistants in view include a Grok Bot, ChatGPT, and others. The bridge is not limited to one product. Example: an operations assistant asks Infie to build a project waitlist page, and Infie returns a plan, then a proposed change for human approval; conversely, Infie asks the assistant to research a funding program, draft an email for approval, or look something up while a coding session continues.

**Proposed approach (to be validated):**

- Expose Infie as an **MCP server** (tools such as "submit task", "get task status", "get plan", "approve or reject proposal") so any MCP-capable assistant can call her.
- Give Infie an **MCP client** and/or an **ACP/agent-to-agent** path so she can call out to an assistant.
- A simple task envelope: id, goal, constraints, acceptance checks, requester, status, evidence links, and a required human-approval flag.
- Guided mode applies in both directions: a task passed to Infie can produce plans and proposals, but applying changes in guided mode still needs a human approval. In complete mode she acts within the decisions and permissions the developer has set up. A task passed to an assistant is similarly subject to that assistant's own approval rules (for example, no sending messages without approval).
- Security: authentication between the two sides, least-privilege scopes per task, an audit log, no secrets passed in task text, and treating all incoming task content as untrusted input.

**Questions:** MCP only, or an agent-to-agent protocol such as A2A or ACP-based delegation? How should long-running tasks, cancellation and approvals be modeled? How do we avoid prompt injection across the bridge? What is the smallest demo that proves the idea?

## 10. Models and cost strategy

Goal: keep the cost iSquared carries low enough that a free tier is sustainable, without locking anyone to a vendor, and without iSquared becoming a middleman for the models that do the coding.

iSquared has two kinds of agents, and each follows its own model rule.

**1. Infie and other iSquared agents (such as Jenny)**

- **Default model, included in the plan.** In the prototype's Meet Infie tutorial, Infie explains that she runs on an open-weight model plus a decision model on iSquared's server, included in the user's plan, and that she also has a set of deterministic actions for controlling the UI and project state, so she stays consistent. Which model that will be is not decided.
- **A minimum bar and an approved list.** iSquared sets a minimum quality bar for each iSquared agent and keeps an approved list of models that meet it. Users can supercharge Infie with a stronger local or frontier model from that list in settings, "so long as the model meets the minimum requirements," as the tutorial puts it. The same rule applies to Jenny and any future iSquared agent.
- **What we know so far.** The founder has been forcing a makeshift Infie by combining Jam Session skills (Jamon Holmgren's multi-agent tool) with the MDS Coordinator agent skill (`mds-coordinator`). Among the GPT models tested, `gpt-6.1-sol` handles the job most of the time. `gpt-6.1-terra` and Luna 6 are decent, but each hits walls and makes clear mistakes, Luna more obviously. These are one person's hands-on tests, not benchmarks, so they help set the bar but do not settle it.

**2. Session Agents (the agents that do the actual coding)**

- **Your models, your choice.** Session Agents run on models the user brings: local models, subscriptions the user already has, or model routers such as OpenRouter and similar services. Any combination works. In the prototype, setup offers sign-ins for Claude, ChatGPT, Grok, Gemini and Cline, plus "Use local models," and asks for at least one before continuing.
- **No middleman.** iSquared will not resell or broker these models. Because of that, the IDE needs at least one local or subscription model to do coding work. That is by design.

**Rules for both**

- No single model provider is a dependency.
- For local and open-weight use, candidates with permissive licenses include the Qwen, Hermes 4.x and gpt-oss families. The MDS Coordinator skill already recommends `qwen3-coder:30b` for routine coordination. Reliable structured JSON matters for completion forms.
- Re-verify licenses and prices before committing money (they change weekly), and read custom licenses before building on them.
- Infie's default model is the main model cost iSquared carries. Completion forms, donors, grants and paid plans help cover it.

**Questions:** what should the minimum bar for Infie and Jenny be, and how do we test models against it in public? Can an open-weight model clear it at a cost a free tier can carry? Which model routers should Session Agents support first? How do we measure quality per dollar honestly? Which open models are reliably good at schema-valid JSON and tool calling today?

## 11. How the IDE evolves (open)

A desktop IDE prototype already exists and is the primary local surface. This section is about how that prototype evolves, including what it is hosted on. It is not a question of whether the project has an IDE. The stack decision is still open. Code-OSS was one host option considered; it is not a claim about what the current prototype is built on.

The leading idea is to use ACP as an interoperability seam with other editors, so Infie can work in the IDE and also in other editors. Other directions are still under evaluation. This plan does not choose a host.

| Option | Pros | Cons |
| --- | --- | --- |
| Code-OSS (one host option considered) | Largest extension ecosystem, familiar | We would maintain a fork; heaviest maintenance |
| Exact (Expo's Rust app framework) | Good long-term fit with an Expo background | Very young (pre-alpha as described by its authors); we would build the shell ourselves |
| Zed (and its agentic editor) | ACP support today; fast editor | Overlaps with parts of our review flow; license and openness of the newer pieces unverified |

**Question:** if we use ACP as the seam with other editors, where does that fall short of a deeper change to the IDE? Which host option should we take forward, and why?

## 12. Phases and milestones (all PROPOSED, dates not committed)

- **Phase 0, now through the end of December 2026: plan and listen.** Publish this plan in a public repository, collect feedback from experts and peers, record what we acted on. Stand up isquared.dev mail and a one-page site. No outreach until the project mailbox exists. No new product code required.
- **Phase 1, proposed January 2027: foundation.** Finalize the stack decision, including how the IDE prototype evolves. Draft the completion form schema v0 and the collaboration-mode behavior spec (guided and complete). Skills pack skeleton. First public license and contributor docs.
- **Phase 2, proposed February to March 2027: prove the seams.** Infie as an MCP server and ACP agent. Run the Cline SDK harness plus a second harness behind the adapter. First end-to-end guided session on a real project. First bridge demo with a personal AI assistant.
- **Phase 3, proposed Spring 2027: closed beta.** Small group of testers, completion form v1, local redaction and preview flow, first learning-data review process.
- **Phase 4, proposed mid-2027: public beta.** Free tier with completion forms, paid-private option design, documentation and accessibility work. Depends on funding and legal review.
- **Phase 5, later: sustainability and governance.** Hosting, support and managed services (only if consistent with the mission and the nonprofit), formal governance.
- **i² Memory milestones (section 17), proposed:** Early January 2027, a dedicated VPS for i² (IONOS, similar to the founder's current one), kept separate from the founder's existing shared server that runs mail and websites. Right after that VPS is set up, a memory beta. The protocol decision is still open and has to be made before or during the beta.

Each phase has an exit review with outside feedback before the next begins.

## 13. Governance and organization

- **Settled:** iSquared is 100% planned to be a nonprofit, and it will always stay a nonprofit. This is not up for debate; only the legal route to get there is.
- **Today:** an independent open-source project led by its founder. Not yet a legal entity. No tax-exempt status yet. Until the legal step is done, we do not claim to be a registered nonprofit.
- **Under evaluation (the route, not the destination):** (a) join a fiscal sponsor first so we can accept donations and grants early; (b) form a North Carolina nonprofit corporation and later seek federal 501(c)(3) recognition; or both, in that order. Staying an independent open-source project is only the interim state until one of these is done. Incorporation is not the same as tax exemption, and these routes have different costs, filings, board duties and limits on private benefit. We plan to verify with primary sources and a qualified professional before choosing.
- **Open questions:** what a minimum viable advisory board looks like; how contributors' work, the dataset and trademarks are owned; how optional paid services would fit inside a nonprofit; what conflict-of-interest rules we need from day one.
- **Licensing (tentative until the core team forms):** the existing MDS repository is MPL-2.0. New organization repositories use Apache-2.0 (patent grant, common for agent tooling). The shared learning / knowledge dataset is tentatively CC BY 4.0. These choices can be revisited when the core team is in place.

## 14. Funding needs

We need help in three forms: **AI tokens and model credits**, **developer and infrastructure credits** (hosting, CI, storage, GPU for demos), and **real money** (a small budget for development, security and privacy review, accessibility, documentation, legal review and administration). A prior internal draft grant request in the low thousands of dollars, spread over about four months, is not an awarded budget.

Section 17 suggests, and does not decide, that free hosted memory would be funded by a paid sharing and teams layer tied to IDE subscriptions, plus donations (Ko-fi), grants, and sponsor credits, with fair-use limits and abuse protection.

Programs we are exploring as possible targets (**none applied for, nothing awarded, eligibility to be re-verified**): open-source grants from agent and coding-tool companies, fiscal sponsorship, programs offering API or cloud credits to open-source projects, and small technology microgrants. Most of these want a public, licensed repository first, which is one reason the first repository exists.

**Question:** what funding sources have worked for early open-source developer tools with no entity yet? What should we avoid?

## 15. Risks

- Scope: too much for one founder and a few volunteers. Mitigation: narrow phases, borrow existing standards.
- Dependence on fast-moving young projects (Exact, newer editors, harnesses). Mitigation: neutral adapters, standards.
- Perverse incentives in the free tier (junk forms, privacy leakage). Mitigation: validation, redaction, preview, humans in the loop.
- Legal and privacy: learning data, consent, minors. Mitigation: legal review before any dataset is published.
- Cost: the spend on Infie's default model outrunning funding. Mitigation: a low-cost default model that still meets the bar, users supplying their own models for Session Agents, local models, caps.
- Prompt injection and permission abuse across tools and bridges. Mitigation: Guided mode, least privilege, audit logs.
- Credibility: a new, unproven project. Mitigation: honesty about status, public plan, small shippable steps.

## 16. Later

These items are planned for later work. They are not in the current phases and are not scheduled.

- **Jenny and Exact:** Jenny helps you decide what framework a new project will use. In the prototype she suggests Exact or Expo React Native. Exact is the framework used in the demo prototype. Jenny follows the same model rule as Infie (section 10).
- **Learning and play:** levels, tutorials and games as IDE widgets; a games SDK; and a marketplace.
- **Alternative input:** the IDE and Infie should also be usable in a controller-only mode and a voice-only mode.
- **Shared sessions for teams (idea, Dec 5):** teammates could share sessions, and the agents working in them. Example: Johnny is working on Session X and goes AFK; Simon joins Session X from his own computer, tests the changes, and marks the human-testing step done for Johnny. This needs a team setup (a shared workspace, roles, joining or handing off a live session, and presence) and more detailed task tracking (who did each step, and who did the human testing). The founder's view: it would "TOTALLY be worth it." Not designed or scheduled. Section 17 has a separate suggestion, not a decision, for memory sharing and work-team roles as a paid layer.

## 17. Additional public features

As a public-benefit effort dedicated to sharing AI knowledge, i² could host public features beyond the IDE. Plan v0.1 included one early idea: a shared AI memory / "second brain" hub, where developers and AI users keep structured knowledge (decisions, notes, project context) in open formats such as Markdown note vaults, so agents across tools (for example Claude, Grok, Cursor, and Infie) can use the same context without constant re-explaining, and so the user owns and controls their data. i² Memory grows out of that idea.

**i² Memory: free hosted user and project memory for everyone.** (Dec 14, 2026)

- **Decided:** i² will host both user memory and project memory, free for everyone. User memory is personal, like ChatGPT's memory. Project memory is the i² project folder concept (section 4). The session completion form (section 1) is the free tier for IDE sessions.
- **Decided:** Notes are stored as plain Markdown that also opens in Obsidian. These are Obsidian-compatible files. i² does not bundle or build on the Obsidian app.
- **Decided:** It is usable from the i² IDE and from other coding agents (Cursor, Claude Code, and ChatGPT) through a connector, plus a generated AGENTS.md.
- **Suggested, not decided:** sharing and work teams, with workspace, project, and member roles, as the paid layer tied to IDE subscriptions. In that suggestion, free memory is funded by the paid layer plus donations (Ko-fi), grants, and sponsor credits, with fair-use limits and abuse protection.
- **Open:** the protocol is not decided. Either (a) build on MCP and publish a thin open spec on top of it, the working name being i² Memory Profile (note format, scopes, versioning, sync feed), or (b) define a new protocol.
- **Hosting:** a dedicated i² VPS, kept separate from the founder's existing shared server that runs mail and websites. Getting that VPS is a milestone below.

**Proposed milestones** (see also section 12):

1. **Early January 2027:** get a dedicated VPS for i² (IONOS, similar to the founder's current one).
2. **Right after that VPS is set up:** launch a memory beta.
3. **Before or during the beta:** make the protocol decision above. It is still open.

Feedback is welcome, including on the open protocol choice.

## 18. Research directions (ideas)

iSquared plans to explore quantum computing carefully and in the open, without claiming a quantum advantage it has not measured.

A public starting point already exists, separate from the IDE: the open-source [Quantum API](https://github.com/DavidJGrimsley/quantum-api). Its LICENSE file contains the Apache License, Version 2.0. It is a Qiskit-based service with a live, documented endpoint, SDKs and engine plugins, a simulator path, a classical fallback and optional bring-your-own IBM Quantum hardware jobs, and it has already been used in games and educational demos. Whether that work later moves under the iSquared organization is not decided here.

How we would approach it:

- **Start classical:** the IDE, Infie and production workflows run on classical computing first. A classical result stays the baseline and the decision-maker until a comparison shows otherwise.
- **Run in tandem:** for selected, frozen workloads, run a quantum approach (simulator and, where it makes sense, real hardware) alongside the classical one for a period, and compare result quality, cost, speed (including hardware queue time) and reproducibility.
- **Apply where it helps:** adopt a quantum method only where that comparison shows a real benefit, and publish what we learn, including negative or inconclusive results.

Ideas we might explore (none of these have been designed):

- **Quantum Engineering Studio:** maybe a space in the IDE to build circuits and try small quantum experiments, with approval before anything runs on real hardware.
- **Infie Portfolio Optimizer:** maybe testing whether quantum methods could help Infie plan and schedule work, with a classical solver always kept as the baseline.
- **Quantum Benchmark Lab:** maybe running the same task classically and on quantum hardware side by side, and publishing how they compare before recommending anything.

Any result would be clearly labeled as coming from quantum hardware, a simulator or a classical computer.

**Status:** idea only, not designed or scheduled. We want guidance from quantum computing experts before starting any of it, and quantum research will not be presented as a shipped or performance feature of the IDE. This direction may also interest grant makers and research partners.

## 19. Open questions

1. A desktop IDE prototype already exists. The stack decision, including the host, is still open (Code-OSS was one host option considered). Is using ACP as the seam with other editors the right evolution, or will the IDE need a deeper change?
2. Is the completion-form-for-free-access trade fair and workable? What would make you opt in or out?
3. What belongs in a first skills pack, and what should be left out?
4. Where should the permission and policy logic live?
5. How should the bridge between personal AI assistants and Infie be modeled (MCP only, or agent-to-agent too)?
6. What is a defensible minimum model bar for Infie and other iSquared agents, and how should it be tested?
7. Which legal and governance route fits a project like this?
8. How do we measure public benefit and learning outcomes honestly?
9. i² Memory (section 17) still has an open protocol choice. Should that protocol build on MCP, with a thin open spec on top (working name i² Memory Profile: note format, scopes, versioning, sync feed), or should it be a new protocol?

## 20. What feedback we want

Please answer only the parts you know. Short answers are very welcome.

**Product and mission**

- Is the free-access-for-completion-forms idea clear, fair and workable? What would break it?
- Who is this for first (learners, solo developers, open-source maintainers)? Are we trying to serve too many?

**Architecture and stack**

- Are skills + MCP + ACP the right seam between the desktop IDE and other editors? What is missing?
- Is Cline SDK a sound first harness? Which second harness best proves neutrality?
- Where would you put the permission and policy layer?

**Infie collaboration modes and safety**

- Is guided mode's "propose, and do not apply without approval" boundary the right default? What approval UX has worked for you? Where would you draw complete mode?
- What attack paths worry you most (prompt injection, tool abuse, data leakage)?

**Completion form and learning pipeline**

- What fields are valuable and not burdensome? What should never be collected?
- How would you detect low-effort or abusive submissions fairly?
- What would you want to see in the redaction and preview step before you trusted it?

**Skills pack**

- Which first five skills would you build? Any public skills or patterns we should study (with licenses we can respect)?

**i² Memory**

- Is free hosted user memory and project memory, as plain Markdown, a useful public feature to grow out of the second-brain idea?
- For the open protocol choice, would you build on MCP with a thin spec (i² Memory Profile), or define a new protocol?

**Personal AI assistants and Infie**

- Is MCP enough, or should we also support agent-to-agent protocols? How would you handle approvals and cancellation across the boundary?

**Models and cost**

- How would you set and test a minimum model bar for a coordinating agent like Infie? Which open models do you trust for tool calling and structured JSON today? Which model routers should Session Agents support first?

**IDE evolution**

- A desktop IDE prototype already exists, and the host / stack decision is still open (Code-OSS was one option considered). If you have shipped on Code-OSS, Zed or Exact, what do you wish you had known about choosing a host and using ACP as a seam with other editors?

**Phases, governance and funding**

- Is the proposed phasing realistic? What would you cut?
- Which governance route would you choose at this stage, and why?
- Which funding sources are worth our time, and which are traps?

**Collaboration**

- If you might want to advise or contribute, what role would fit your time (a review conversation, a specific skill, an advisory seat)? No commitment is being asked for.

## 21. How to respond

This plan lives in this repository: [github.com/iSquared-dev/roadmap](https://github.com/iSquared-dev/roadmap).

Feedback goes to [GitHub Discussions](https://github.com/iSquared-dev/roadmap/discussions) (already enabled) or to [issues](https://github.com/iSquared-dev/roadmap/issues). You can also email partnerships@isquared.dev, grants@isquared.dev, or office@isquared.dev.

We will keep a visible log of feedback received and what we changed because of it ([FEEDBACK-LOG.md](FEEDBACK-LOG.md)).
