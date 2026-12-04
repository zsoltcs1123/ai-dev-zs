# Skills Index

Standalone skills only. Bundle-owned skills (e.g. `wiki` in [llm-wiki](../bundles/llm-wiki/)) install with `./skills/install.sh --bundle llm-wiki`. The same bundle also pulls in shared `summarize`, `quick-summarize`, and `citations` from this catalog.

| Skill | Description | External | Source |
| ----- | ----------- | -------- | ------ |
| [adr](./adr/SKILL.md) | Draft an Architecture Decision Record. Use when the user says "new ADR", "write an ADR", "record a decision", or "/adr". | | |
| [agent-usefulness](./agent-usefulness/SKILL.md) | Audits prose (file or folder) for signal-to-noise, duplication, safe cuts. Folder: one pass per file. /agent-usefulness. | | |
| [architecture](./architecture/SKILL.md) | Change-scoped system architecture: components, contracts, data flows, inward dependencies. | | |
| [capture-idea](./capture-idea/SKILL.md) | Captures an idea from freeform input or conversation as concise bullet points | | |
| [citations](./citations/SKILL.md) | Pull concrete cited sources from input text (papers, URLs, DOIs, standards) | | |
| [code-review](./code-review/SKILL.md) | Reviews code changes against code quality, conventions, principles, security, testing, and spec conformance | | |
| [code-review-hub](./code-review-hub/SKILL.md) | Multi-dimension code review in one slash command. Maps intent to dimensions, resolves the target without guessing, runs one subagent per dimension, merges one report. Dimensions: implementation, intent, conformance, security, testing, simplicity, structure. | | |
| [consolidate](./consolidate/SKILL.md) | One canonical home per fact across markdown; cut redundancy, reorder for logic. Single file, list, or folder (recursive `.md`). /consolidate. | | |
| [fix-code](./fix-code/SKILL.md) | Fix an explicit issue list from chat or a file; verify each item, interactive or batch | | |
| [structural-review](./structural-review/SKILL.md) | Reviews code organization — layout, naming, responsibilities, dependencies, surface, and structural oddities | | |
| [delivery](./delivery/SKILL.md) | Deliver an approved plan in an isolated git worktree or the main checkout. Repo facts cached in a durable markdown note outside the repo. | | |
| [new-skill](./new-skill/SKILL.md) | Creates a portable Agent Skill from a user description | | |
| [pr-mergeability](./pr-mergeability/SKILL.md) | Score a GitHub PR on operational risk, impact, and maintainability risk; recommend a review action. Requires a github.com pull URL. | | |
| [program-design](./program-design/SKILL.md) | Change-scoped program design: code shape, types, call flow, file layout, vertical slices. | | |
| [system-architecture](./system-architecture/SKILL.md) | System-scoped architecture: components, data, inward dependencies, tech stack as plugins. | | |
| [project-seed](./project-seed/SKILL.md) | Explores a project idea and produces a seed document — enough to create and bootstrap a new code repository | | |
| [project-vision](./project-vision/SKILL.md) | Produces the vision document for a project through guided conversation | | |
| [quick-summarize](./quick-summarize/SKILL.md) | Distills any text into a brief, high-signal summary without full structure | | |
| [review-skill](./review-skill/SKILL.md) | Reviews Agent Skills for spec conformance, usability, token efficiency, and scope | | |
| [solution-review](./solution-review/SKILL.md) | High-level whole-solution design review (code or design doc): mermaid + scannable text, problem inference, verdict, patterns, simplification, alternatives—no severity-graded issue lists. /solution-review. | | |
| [style-gdocs](./style-gdocs/SKILL.md) | Applies Google developer documentation style to chat replies and written docs (manual invoke only) | | |
| [summarize](./summarize/SKILL.md) | Summarizes articles, blog posts, papers, or any text into a structured, scannable format | | |
| [tighten](./tighten/SKILL.md) | Tightens existing prose: cut redundancy and fat, keep every important fact. Chat or file. | | |
| [technical-writing](./technical-writing/SKILL.md) | Layered technical-writing standard: Diátaxis structure, Google developer style sentences, STE instruction rules, Global English syntax. Use for /technical-writing. | yes | [cursor/plugins](https://github.com/cursor/plugins/blob/main/pstack/skills/technical-writing/SKILL.md) |
| [unslop](./unslop/SKILL.md) | Cut AI tells from any writing | yes | [cursor/plugins](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md) |
| [caveman](./caveman/SKILL.md) | Ultra-compressed communication mode; cuts output tokens while keeping technical accuracy | yes | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/blob/main/skills/caveman/SKILL.md) |
| [caveman-compress](./caveman-compress/SKILL.md) | Compress a memory file into caveman format to save input tokens | yes | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/blob/main/skills/caveman-compress/SKILL.md) |
| [caveman-help](./caveman-help/SKILL.md) | Quick-reference card for caveman modes, skills, and commands | yes | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/blob/main/skills/caveman-help/SKILL.md) |
| [caveman-review](./caveman-review/SKILL.md) | Compressed code review — one line per finding with location, problem, and fix | yes | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/blob/main/skills/caveman-review/SKILL.md) |
| [codebase-design](./codebase-design/SKILL.md) | Shared vocabulary for designing deep modules | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/SKILL.md) |
| [domain-modeling](./domain-modeling/SKILL.md) | Build and sharpen a project's domain model | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md) |
| [grill-me](./grill-me/SKILL.md) | Relentless interview to sharpen a plan or design | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) |
| [grilling](./grilling/SKILL.md) | Grill the user relentlessly about a plan, decision, or idea | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) |
| [improve-codebase-architecture](./improve-codebase-architecture/SKILL.md) | Scan a codebase for deepening opportunities, present a visual report, then grill through your pick | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md) |
| [retro](./retro/SKILL.md) | Session retrospective: propose environment fixes (checks, navigation pointers, reviewer standards), not code changes. Use `/retro`. | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md) · [aihero.dev](https://www.aihero.dev/skills-retro) |
| [teach](./teach/SKILL.md) | Teach the user a new skill or concept within this workspace | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/teach/SKILL.md) |
| [wayfinder](./wayfinder/SKILL.md) | Plan large work as decision tickets on your issue tracker; resolve one at a time | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md) |
| [writing-for-agents](./writing-for-agents/SKILL.md) | Writing documents for agents. Use when creating or editing skills, or modifying AGENTS.md or CLAUDE.md. | yes | [mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md) |
| [show-me](./show-me/SKILL.md) | Help the user understand the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts. | yes | [humanlayer/skills](https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md) |
