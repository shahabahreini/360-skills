# 360-skills

[![License: MIT](https://img.shields.io/github/license/shahabahreini/360-skills?color=blue)](LICENSE)
[![Agent Skills format](https://img.shields.io/badge/format-agent--skills-black)](https://agentskills.io)
[![Install via skills.sh](https://img.shields.io/badge/install-skills.sh-black)](https://skills.sh)
[![llms.txt](https://img.shields.io/badge/llms.txt-standard-blue)](llms.txt)
[![CI](https://github.com/shahabahreini/360-skills/actions/workflows/consistency.yml/badge.svg)](https://github.com/shahabahreini/360-skills/actions)

<p align="center">
  <img src="assets/cover-zen-dark.png" alt="360-skills Workflow" width="100%">
</p>

**360-skills is an open collection of Agent Skills that give AI coding agents senior-level expertise for specific, high-stakes tasks.**

Most agents produce plausible work. Each skill in this repository packages the process, judgment, and quality gates of a senior specialist into an installable skill folder, to help agents produce work that can be reviewed against explicit checks. Skills follow the open [Agent Skills](https://agentskills.io) standard and install into Claude Code, Cursor, Codex, Copilot, Windsurf, Gemini CLI, and 70+ other agents through [skills.sh](https://skills.sh).

## Contents

| Topic | What you will find |
|---|---|
| [Install](#install) | Individual skills and optional dependencies |
| [Skills](#skills) | Descriptions and versions |
| [Routing](#which-skill-do-i-need) | Choose the right skill |
| [Workflow](#how-the-skills-work-together) | Shared plans and handovers |
| [Token efficiency](#optional-token-efficiency) | Consent, capabilities, accuracy and measurement |
| [Design principles](#design-principles) | Quality expectations |
| [Skill loading](#how-agent-skills-work) | Progressive disclosure |
| [Repository structure](#repository-structure) | Files and references |
| [Contributing](#contributing) | Validation commands |
| [FAQ](#faq) | Common questions |
| [License](#license) | MIT terms |

## Install

```bash
npx skills add shahabahreini/360-skills
```

The installer lists every skill in this repository and lets you choose which agents to install it for. To install a single skill non-interactively:

```bash
npx skills add shahabahreini/360-skills --skill 360-expert-review --agent claude-code
```

Each skill works individually. Review includes its own minimum plan contract; blueprint is not a required dependency. Install `360-token-efficiency` separately if you want the optional companion. A missing companion never blocks the primary task and is never installed automatically. Keep each skill's supporting `references/` directory with it.

## Skills

| Skill | Description | Version |
|---|---|---|
| [`360-backend-audit`](skills/360-backend-audit) | Deep-audit backend code, write the full report to a file, and brief the user in chat with bugs, updates, and dead weight. Use before or after significant backend work, or when inheriting, refactoring, or handing off services. | 2.4.1 |
| [`360-blueprint`](skills/360-blueprint) | Create an executable plan from a new objective, asking questions until every requirement and default is confirmed, with explicit tasks, constraints, and verification. Use when a goal exists but the path is unclear, or the request is "plan this". | 2.8.1 |
| [`360-execute`](skills/360-execute) | Execute a finalized plan task by task with a persisted coverage ledger, verifying every item against its own acceptance check and keeping chat to short status lines and a final briefing. Optionally delegate routine tasks to lighter models under audit, or run the work in one background executor for a quiet screen. Use when a plan exists and work must begin, or when resuming a partial execution. | 4.0.1 |
| [`360-expert-review`](skills/360-expert-review) | Stress-test a draft plan, write the finalized executable plan back to the same file, and brief the user in chat. Use before executing any plan where a missed case could cause real damage. | 3.7.1 |
| [`360-faculty`](skills/360-faculty) | Commission a short panel of research-backed specialist experts, chosen from a plan's nature, depth, and complexity, each equipped with current methods, standards, and the tools available here to critique and improve the plan from distinct angles. Use when a plan or task needs specialist scrutiny before review, when work must fit this developer's goals and taste, or when a named expert team must be created, called, refreshed, or updated. | 4.0.0 |
| [`360-hygiene`](skills/360-hygiene) | Find stale, unused and outdated documents, notes, files and dead code in any project, remove them or bring the README and key docs up to date after one approval, and consolidate the decisions and facts worth keeping into one project record. Use when docs and old plans pile up, the README or other information contradicts or omits what the current code does, or a project needs cleaning before handoff or release. | 1.1.0 |
| [`360-optimize`](skills/360-optimize) | Audit working code and its whole toolchain — build, test, lint, CI, and runtime libraries — for zero-cost speed, weight, and reliability gains, verifying every claim against the pinned versions and measuring before ranking. Use when existing code must run faster, lighter, or more robustly without changing what it does, or when a list of proposed tooling or library upgrades needs a verdict. | 3.1.1 |
| [`360-token-efficiency`](skills/360-token-efficiency) | Reduce avoidable token cost on any agent host by probing its real capabilities and applying cache-, turn- and output-aware techniques with verified handovers. Use as an optional, session-approved companion when token cost or context growth matters, with strict preservation of task requirements by default. | 2.2.1 |

## Which Skill Do I Need?

| Your situation | Load | Not for |
|---|---|---|
| Backend correctness, dead weight, structure, or observability needs auditing | `360-backend-audit` | Not for planning work that does not exist yet (`360-blueprint`), executing a plan (`360-execute`), measured performance and toolchain tuning (`360-optimize`), or documentation and file cleanup (`360-hygiene`) |
| Docs, plans, files or dead code have gone stale and need cleaning | `360-hygiene` | Not for auditing backend correctness or performance (`360-backend-audit`), toolchain and speed tuning (`360-optimize`), or planning new work (`360-blueprint`) |
| A goal exists, but no plan yet | `360-blueprint` | Not for hardening a plan that already exists (`360-expert-review`) or building one that is already final (`360-execute`) |
| An authorized plan needs implementation or resumption | `360-execute` | Not for creating plans (`360-blueprint`) or reviewing drafts (`360-expert-review`) |
| A draft plan needs adversarial review | `360-expert-review` | Not for drafting plans from scratch (`360-blueprint`) or executing a finalized plan (`360-execute`) |
| A plan needs specialist angles, tailoring to this developer, or a named expert team | `360-faculty` | Not for writing the plan itself (`360-blueprint`), attacking a finished draft (`360-expert-review`), or building one (`360-execute`) |
| Working code needs performance or weight recommendations | `360-optimize` | Not for greenfield design (`360-blueprint`), not for executing changes (`360-execute`), not for correctness or dead-weight hunts (`360-backend-audit`) |
| Context growth or avoidable token overhead matters; optional companion | `360-token-efficiency` | Not for creating plans (`360-blueprint`), executing the task itself (`360-execute`), or optimizing application performance (`360-optimize`) |

## How the Skills Work Together

Every skill that delivers an artifact writes the full version for the next agent and prints a short Reader's Briefing for you: what changes, what to expect, and the risks, in plain language. On completion, each skill offers an interactive next-action recommendation based on the actual result and project stage. Choose the suggested step, stop, or write a custom direction outside the flow. Existing next-step instructions are honored without another prompt; the token-efficiency companion shares its parent’s prompt. Suggestions never authorize work by themselves.

Most skills hand off to one another sequentially on the same piece of work. Two are more flexible: `360-faculty` attaches wherever expertise is needed — before planning, after a draft, or ahead of review — and `360-token-efficiency` is an optional companion active only with session approval.

```mermaid
flowchart TD
    Objective([Objective to plan]) --> Blueprint["360-blueprint: draft the plan"]
    Blueprint --> Review["360-expert-review: stress-test and finalize the plan"]
    Blueprint -.->|specialist angles needed| Faculty["360-faculty: specialist panel improves the plan"]
    Faculty --> Review
    Review -->|concrete blocker or revision| Blueprint
    Review --> Execute["360-execute: run the finalized plan task by task"]
    Execute --> Audit["360-backend-audit: audit the resulting backend code"]
    Audit --> Optimize["360-optimize: audit for zero-cost speed and weight"]
    Optimize -->|findings seed the next objective| Objective
    Execute -.->|docs and files left stale| Hygiene["360-hygiene: clean stale material, keep one record"]
    Audit -.->|doc and file cleanup| Hygiene

    Faculty -.->|house style before planning| Blueprint
    Faculty -.->|which lenses this review needs| Review

    Efficiency["360-token-efficiency: optional with session consent"] -.-> Blueprint
    Efficiency -.-> Faculty
    Efficiency -.-> Review
    Efficiency -.-> Execute
    Efficiency -.-> Audit
    Efficiency -.-> Optimize
    Efficiency -.-> Hygiene
```

Plan producers and consumers carry the same local contract. Every task has ID, What, How, Where, Depends on, Skills (list or `None`), `Parallel: yes | no`, `Effort: S | M | L`, `Priority: must | should | could`, and an observable Done when. Only should/could work can sit below the cut line. Preserve checkpoints, change policy, replanning triggers, traceability, stable IDs and user decisions.

Readiness moves from `Draft` to `Ready for review` to `Reviewed and ready to execute`. Material edits invalidate prior review; execution progress stays in the coverage ledger. A direct user instruction to execute a supplied plan is sufficient authorization without forcing another skill review; record that basis honestly. Handover fields are Context, Decisions, State (done / pending / blocked), Remaining tasks (what, how, where), Verification, and Risks and how to detect them early.

- **`360-blueprint`** turns a vague goal into a complete, unambiguous plan written directly to a file, asking question rounds until nothing is left to assume, briefing the user in chat with key decisions, assumptions, and risks.
- **`360-faculty`** seats a short panel of specialists chosen by mapping the plan's failure surfaces to owners. Before judging, each seat is commissioned: it researches its craft's current methods, standards and evidence at a depth set by the stakes, and is equipped with the tools this environment actually offers. Seats edit the plan in place, flag findings outside their lane to the right owner, and the session ends with a plain-language briefing. Faculty also remembers the developer's preferences, caches dated expertise per role, and saves reusable teams.
- **`360-expert-review`** tests that plan against relevant concrete failure cases, writing the finalized plan back to the file and briefing the user in chat.
- **`360-execute`** builds it, tracking every task in a coverage ledger written to disk and verifying each against its own acceptance check with evidence. The default `lean` mode keeps chat to short status lines at the lowest token cost; `quiet` moves the work into one background executor for a clean screen. Delegating routine tasks to lighter models is optional and always audited.
- **`360-backend-audit`** audits the resulting backend code for correctness, duplication, performance risks, and observability, writing the full report to a file and briefing findings in chat.
- **`360-optimize`** inventories the whole stack (build, test, lint, CI, runtime libraries and hot-path I/O), verifies each candidate against the pinned versions, gives supplied recommendation lists a verdict per item, and ranks zero-cost speed, weight, and reliability gains with conservative expected effects written to a file and briefing highlights in chat.
- **`360-hygiene`** inventories docs, plans, files and dead code with evidence of use, asks once for approval, removes or updates what is proven stale, and consolidates kept decisions and facts into one project record with a recoverable cleanup log.
- **`360-token-efficiency`** runs alongside the active task with session consent. It probes what the host agent (Claude Code, Codex, Gemini, Copilot, Cursor and others) actually exposes and cuts cache misses, turns and output while preserving requirements and required checks; it never overrides a parent skill's or user's explicit choices.

Blueprint and expert review inspect the current project stage and completed work before asking questions. They clarify remaining gaps in interactive rounds with evidence-backed recommendations and a free-text note option, resolving material decisions while recording supported reversible defaults. When interactive tools are unavailable, they use equivalent choices and notes in chat.

Each skill also works standalone: ask `360-faculty` which expertise a plan needs without seating anyone, skip straight to `360-expert-review` for a plan someone else drafted, point `360-execute` at a plan someone else finalized, run `360-backend-audit` on existing code with no plan involved at all, audit working code for performance and weight with `360-optimize`, or apply `360-token-efficiency` to any task regardless of which other skills are in play.

## Optional Token Efficiency

Every sibling offers the companion once per session and reuses your approval or refusal across handoffs. Explicitly invoking it approves it for that session; a generated plan listing it does not. Unanswered offers leave it inactive. You can revoke consent immediately. A new session starts without approval, and consent does not authorize cross-session memory writes. Declining still permits ordinary efficient work.

The companion chooses techniques from capabilities the host actually exposes: search, selective reads, tool discovery, result processing, recoverable artifacts, context management, caching controls, delegation, and telemetry. Unknown capabilities stay unavailable. It does not rewrite agent configuration or installed instructions.

Strict accuracy is the default: never intentionally weaken requirements, exact values, evidence, uncertainty, or verification to save tokens. This is a working rule, not a guarantee that an AI cannot make mistakes. Potentially lossy compression requires separate approval of the technique, task-specific metric and tolerance. Missing or conflicting evidence triggers fuller retrieval or the ordinary workflow.

Caching can reduce processing cost without reducing context size. Savings reports are optional; absent telemetry is labeled `UNMEASURED`. Comparisons include skill loading, summarization, retries and delegation overhead, and use the same acceptance checks. See [evidence and limitations](skills/360-token-efficiency/references/evidence-and-techniques.md) and the [evaluation record](docs/validation/token-efficiency-redesign.md).

All skills prefer files where supported, honor explicit output requests, and provide complete in-session deliverables when files are unavailable. They label that fallback honestly.

## Design Principles

Understand the intended outcome, establish the relevant facts, choose the simplest supported action, and verify the result. When evidence is insufficient, preserve uncertainty and identify the next useful check.

1. **Evidence**: distinguish observed facts, supported defaults, assumptions and unknowns. Expert lenses advise; evidence validates.
2. **Proportionate coverage**: check relevant requirements, likely failures and severe plausible failures; disclose inspection limits.
3. **Observable gates**: an unknown check never becomes a pass. A completed assessment with limitations does not verify a proposed implementation.
4. **Simple decisions and recovery**: resolve routine choices within authorization, ask about material departures, and reconcile current state before resuming or retrying.

These rules reduce reliance on unstated judgment; they cannot guarantee flawless performance from every model. See the [logic review and scenario evidence](docs/validation/skill-logic-review.md).

## How Agent Skills Work

A skill is a folder containing a `SKILL.md` file with a `name`, a `description`, and step-by-step instructions. Agents load skills through progressive disclosure: they scan every skill's name and description at startup, then load the full instructions only when a task matches. This keeps many skills available at once without bloating the agent's context window. See the [Agent Skills specification](https://agentskills.io) for the full format.

## Repository Structure

```
360-skills/
├── README.md                  Project overview and install instructions
├── AGENTS.md                  Contributor guide for adding new skills
├── CONTRIBUTING.md            Quick pointer to contributor guide
├── llms.txt                   Machine-readable index for AI engines
├── llms-full.txt              Full compiled context for single-fetch LLM ingestion
├── LICENSE                    MIT license
├── docs/validation/           Redesign coverage and behavioral evaluation record
├── scripts/
│   ├── build-llms-full.mjs    Compiles full documentation into llms-full.txt
│   ├── check-consistency.mjs Validates metadata, contracts, links and indexes
│   ├── lib/                   Shared validator conventions
│   └── consistency.test.mjs   Valid and invalid repository fixtures
├── .github/workflows/
│   └── consistency.yml        Tests and validates on main pushes and PRs
└── skills/
    ├── 360-blueprint/
    │   └── SKILL.md           Skill definition and instructions
    ├── 360-faculty/
    │   ├── SKILL.md           Skill definition and instructions
    │   └── references/        Research protocol, seat profiles, optional roster
    ├── 360-expert-review/
    │   └── SKILL.md           Skill definition and instructions
    ├── 360-execute/
    │   └── SKILL.md           Skill definition and instructions
    ├── 360-backend-audit/
    │   └── SKILL.md           Skill definition and instructions
    ├── 360-hygiene/
    │   └── SKILL.md           Skill definition and instructions
    ├── 360-optimize/
    │   └── SKILL.md           Skill definition and instructions
    └── 360-token-efficiency/
        ├── SKILL.md           Skill definition and instructions
        └── references/        Evidence, techniques and host adaptation
```

Supporting references: faculty has a [research protocol](skills/360-faculty/references/research-protocol.md), research-backed [seat profiles](skills/360-faculty/references/profiles/) grouped by domain, and an optional [seating roster](skills/360-faculty/references/seating-roster.md); token efficiency has optional [evidence and technique guidance](skills/360-token-efficiency/references/evidence-and-techniques.md) and [host adaptation](skills/360-token-efficiency/references/host-adaptation.md) notes. Runtime faculty dossiers belong beside the user's plan and are not part of this catalog.

## Contributing

New skills must follow the structure, naming, and quality bar defined in [AGENTS.md](AGENTS.md). In short: one skill per directory under `skills/`, kebab-case names prefixed with `360-`, required frontmatter (`name`, `description`, `version`), and a fixed section order (Purpose, When to Use, Core Principle, Workflow, Output Format, Quality Gate).

Before opening a pull request, run the consistency validator:

```bash
node scripts/build-llms-full.mjs
node --test scripts/*.test.mjs
node scripts/check-consistency.mjs
```

The checker validates exact frontmatter fields, naming, section order, shared contracts, negative routing, local links, index registration, and compiled documentation (including references). Tests cover valid and invalid fixtures; they do not establish runtime accuracy. Behavioral scenarios and observed limitations live in the evaluation record.

## FAQ

**What is an Agent Skill?**
A portable, version-controlled folder that packages domain expertise and a repeatable workflow into instructions an AI agent can load on demand. See [agentskills.io](https://agentskills.io) for the open specification.

**Which AI agents can use these skills?**
Any agent supported by the [skills.sh](https://skills.sh) CLI, including Claude Code, Cursor, Codex, Windsurf, GitHub Copilot, OpenCode, and Gemini CLI.

**Why is it called 360-skills?**
Because the quality failures that matter most hide in the angles nobody checked. Every skill checks relevant requirements and failure cases, and states the limits of its inspection.

**How do I add a new skill?**
Read [AGENTS.md](AGENTS.md), create `skills/360-<name>/SKILL.md` following the required structure, then register it in this README's skills and routing tables and in `llms.txt`.

## License

[MIT](LICENSE)
