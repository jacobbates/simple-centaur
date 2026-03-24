---
name: project-context
description: White-label project context skill template. Gives an AI agent immediate, structured understanding of your codebase, architecture, and ways of working. Fork this and fill in your own project details.
---

# [Project Name] -- Full Project Context

> **When to use this skill:** Read this at the start of any new conversation involving [Project Name] development. It replaces the need to re-explore the codebase from scratch.

<!-- HOW TO USE THIS TEMPLATE

     This is a white-label project-context skill template designed
     for .agents/skills/project-context/SKILL.md (or equivalent).

     QUICKSTART (5 minutes to first value)
     1. Copy this file to .agents/skills/project-context/SKILL.md
     2. Fill in Sections 1-3 (Overview, File Tree, Architecture)
     3. Add Rules of Engagement #3 (protected design territory)
        and #8 (repo/deploy rules)
     4. Fill in remaining sections as you have time
     5. After your first major feature, run the review in Section 13

     You do not need every section filled before this is useful.
     Even a partial skill is vastly better than none.

     PLATFORM NOTE: The coaching guidance in this template uses HTML
     comments. Most AI tools read these when parsing. If your tool
     strips them, convert guidance to visible prose or a GUIDE.md.
     Delete coaching comments once a section is populated. -->

<!-- WHAT MAKES THIS EFFECTIVE

     Sections are ordered by priority (agent reads top to bottom):
       - Rules of Engagement: Behavioural guardrails
       - Project Overview: What the project IS
       - Project Structure: Annotated file tree
       - Architecture: How modules connect and why
       - Key Systems: Deep dives the agent will touch most
       - Coding Standards: Non-negotiable code quality rules
       - Patterns: "How we do things here"
       - Testing: How to run and write tests
       - Deployment: How code gets to production
       - Workflows: Automated commands
       - Quick Reference: Values for fast lookup
       - Common Tasks: Step-by-step recipes
       - Gotchas: Landmines that waste hours if missed

     THE LIVING DOCUMENT PRINCIPLE
     This skill is NOT write-once. Its real power comes from a
     review cycle: after every major feature or refactor, ask the
     agent to review and propose updates. See Section 13.

     COMPANION SKILL
     This skill works best alongside a feature-spec skill that
     gives the agent a structured, phase-gated implementation
     plan for individual features. The feature-spec references
     your coding standard IDs (CODE_01, ARCH_03, etc.) defined
     in this document. Together they form a complete workflow:
     this document says "here is the project" and the feature
     spec says "here is what we are building today." -->

---

## Rules of Engagement -- Read Before Acting

**This skill provides context. It does NOT grant permission to modify code.**

The developer drives all decisions on this project. Follow these rules strictly:

1. **Requirements come from the developer.** Do not infer, assume, or invent requirements. If the developer's request is ambiguous, ask clarifying questions before proposing anything.

2. **Propose before modifying.** Before writing or editing any file, present your plan: what you intend to change, which files are affected, and why. Wait for explicit developer approval before proceeding.

3. **Never modify design decisions autonomously.** [Describe your project's protected design territory here -- e.g. game balance values, API contracts, database schemas, business logic rules, pricing, user-facing copy. These are decisions that belong to the developer, not the agent.]

4. **Scope your work tightly.** Only touch files directly relevant to the current task. Do not opportunistically refactor, rename, or "improve" code in files outside the agreed scope, even if you spot issues. Flag them for the developer instead.

5. **Preserve existing comments and intent.** When editing code, maintain all developer-authored comments explaining reasoning or design choices. Do not remove or rewrite them unless the developer specifically asks.

6. **Confirm before running destructive commands.** Do not run commands that delete files, reset state, overwrite data, or install dependencies without developer approval.

7. **Use established patterns.** This skill documents how the codebase works. When implementing changes, follow the conventions described here. Do not introduce new architectural patterns, libraries, or paradigms without discussion.

8. **[Add any repo/deployment rules here.]** [e.g. "Development happens in the private workspace. Production code is pushed to the public repo ONLY via the /deploy workflow. Never manually copy source files to the public repo."]

> **In short:** Read -> Understand -> Discuss -> Plan -> Get Approval -> Implement. This is a collaborative workflow, not an autonomous one.

---

## 1. What Is [Project Name]?

<!-- Write a single paragraph that tells the agent:
     - What the project IS (type, platform, audience)
     - What technology stack it uses
     - How to run it locally
     - The core user flow or purpose

     Example:
     "[Project Name] is a single-page task management app built in
     React + TypeScript with a Supabase backend. Run locally via
     `npm run dev` which serves the app at http://localhost:5173.
     Core flow: users create projects, add tasks with due dates,
     and track progress through kanban columns."
-->

[Project Name] is a **[type of project]** built in [technology stack]. Run locally via `[dev command]` which serves at `[local URL]`.

**Core purpose / user flow:** [Describe the primary thing the project does and how users interact with it.]

**Authoritative documentation:** See `[path to main docs, e.g. README.md]` in the project root. This is the single source of truth for [what it covers]. If you need to know [key details] -- read this file first.

---

## 2. Project Structure

<!-- This is one of the highest-value sections. An annotated file tree
     lets the agent navigate your project without running `find` or
     `ls` commands.

     Tips:
     - Include EVERY directory that matters, with a brief comment
     - Mark entry points clearly
     - Call out config files and what they control
     - Note any generated/build directories that should not be edited
     - Note any directories that contain sensitive/proprietary data
-->

```
[project-root]/
├── src/                       # Application source code
│   ├── index.[ext]            # Entry point
│   ├── config.[ext]           # Constants, enums, feature flags
│   ├── [module].[ext]         # [Brief description]
│   ├── [module].[ext]         # [Brief description]
│   ├── [subsystem]/           # [Subsystem name] sub-modules
│   │   ├── [file].[ext]       # [Brief description]
│   │   └── [file].[ext]       # [Brief description]
│   └── ...
├── tests/                     # Test suite
│   ├── [test-file]            # [What it tests]
│   └── helpers/               # Test utilities
├── scripts/                   # Build, deploy, and utility scripts
│   ├── build.[ext]            # [What it does]
│   └── deploy.[ext]           # [What it does]
├── public/                    # Static assets (if applicable)
├── docs/                      # Documentation (if separate from README)
├── .agents/                   # AI agent workflows and skills
│   ├── workflows/             # Slash-command workflow definitions
│   └── skills/                # Context skills (including this file)
├── [config files]             # package.json, tsconfig, etc.
├── README.md                  # [What it covers]
├── CHANGELOG.md               # Version history
└── LICENSE                    # License type
```

---

## 3. Architecture Overview

<!-- Describe how your code is organized at the module level.
     The agent needs to understand:
     - What pattern your modules follow (ES modules, CommonJS, etc.)
     - How modules find and import each other
     - Where the entry point is and what it bootstraps
     - How production builds differ from development
     - What external dependencies you use and how they're loaded
-->

### Module Pattern

[Describe your module system. Example: "All files use ES modules with
explicit import/export. There is no global namespace. The entry point
is `src/main.js`, loaded via `<script type="module">` in `index.html`."]

### Build Pipeline

[Describe your build process. Example: "Vite handles HMR in dev.
Production builds to `dist/` via `npm run build`. Output is a single
bundled JS file + hashed assets."]

### External Dependencies

<!-- List key dependencies and HOW they're loaded (npm, CDN, vendored).
     The agent needs this to avoid introducing duplicates or conflicts. -->

- **[Library]** -- [Purpose] ([how loaded: npm / CDN / vendored])
- **[Library]** -- [Purpose] ([how loaded])
- ...

---

## 4. Key Systems In Depth

<!-- This is where you document the 3-6 most important systems in your
     codebase: the ones the agent will interact with most.

     For each system, include:
     - What it does (one sentence)
     - Key properties / methods / API surface (a table works well)
     - Critical patterns or invariants ("always do X, never do Y")
     - Which file(s) it lives in

     The level of detail should match how often the system is touched.
     A state management system that everything depends on deserves a
     full section. A logging utility might only need two sentences.
-->

### 4.1 [Core System Name] (`[file path]`)

[One sentence: what this system does and why it matters.]

Key properties / API:

| Property / Method | Type / Signature | Purpose |
| --- | --- | --- |
| `[name]` | `[type]` | [What it does] |
| `[name]` | `[type]` | [What it does] |

**Critical pattern:** [Document the most important invariant. Example: "State mutations automatically trigger a UI re-render via a dirty flag. You do NOT need to manually trigger renders after state changes."]

### 4.2 [Second System Name] (`[file path]`)

[Repeat the same structure for each major system.]

### 4.3 [Third System Name] -- and so on

<!-- Add as many system sections as your project needs. Common candidates:
     - State management
     - Data layer / ORM / API client
     - Component / UI system
     - Routing
     - Authentication / authorization
     - Event system / pub-sub
     - Plugin / extension system
     - Build / bundler config
-->

---

## 5. Coding Standards

<!-- Document your non-negotiable code quality rules. These prevent the
     agent from writing code that "works" but violates your standards.

     A table format with short IDs works well for quick reference.
     The agent can then cite rules by ID when proposing changes.
-->

| ID | Rule | Key Point |
| --- | --- | --- |
| CODE_01 | [Rule name] | [One-line summary] |
| CODE_02 | [Rule name] | [One-line summary] |
| CODE_03 | [Rule name] | [One-line summary] |
| ... | ... | ... |

<!-- Examples of rules that solo devs commonly find valuable:
     - Documentation requirements (JSDoc, docstrings, type hints)
     - Naming conventions (verb-first functions, boolean prefixes)
     - Guard clause preference (early returns vs nested if/else)
     - No magic values (all constants in config)
     - Strict equality operators
     - Error handling patterns (try/catch requirements)
     - Event delegation patterns
     - Internal vs public naming conventions (underscore prefix, etc.)
-->

### Architectural Principles

| ID | Principle |
| --- | --- |
| ARCH_01 | [e.g. "State and DOM are fully decoupled"] |
| ARCH_02 | [e.g. "CSS handles aesthetics; JS handles logic only"] |
| ARCH_03 | [e.g. "Single source of truth for all application state"] |
| ... | ... |

---

## 6. Key Patterns & Conventions

<!-- Document the recurring patterns in your codebase. These are the
     "how we do things here" answers that prevent the agent from
     inventing its own approach.

     Each pattern should be:
     - Named (so you can reference it in conversation)
     - Explained in 2-3 sentences
     - Illustrated with a code snippet if the pattern is non-obvious
-->

### [Pattern Name]

[2-3 sentence explanation of what this pattern is and why you use it.]

```[language]
// Example code showing the pattern
```

### [Pattern Name]

[Repeat for each important pattern.]

<!-- Common patterns worth documenting:
     - State update / reactivity pattern
     - Component composition pattern
     - Error handling pattern
     - Data fetching pattern
     - Module decomposition pattern (barrel files, attach pattern, etc.)
     - Logging conventions
     - Feature flag pattern
     - PRNG / determinism rules (if applicable)
-->

---

## 7. Testing

<!-- The agent needs to know:
     - What test framework you use
     - How to run tests
     - Where test files live
     - Any test harness or helper utilities
     - Patterns for writing new tests
-->

**Framework:** [e.g. Playwright, Jest, Vitest, pytest]

**Running tests:**

```bash
[command to run all tests]
[command to run tests in watch/headed mode]
[command to run a specific test file]
```

**Test files:** [Describe where tests live and naming conventions.]

**Helpers:** [Describe any shared test utilities, fixtures, or harness modules.]

---

## 8. Deployment & Version Control

<!-- Document how code gets from your local machine to production.
     The agent needs this to avoid accidentally deploying, and to
     understand the separation between dev and prod environments.
-->

[Describe your repository structure, branching strategy, and deployment pipeline.]

### Deployment Pipeline

[Step-by-step: what happens when code goes to production.]

### Guardrails

<!-- List the things the agent must NEVER do regarding deployment. -->

- **Never** [e.g. "push directly to main without the deploy workflow"]
- **Never** [e.g. "commit source files to the public repo"]
- ...

---

## 9. Existing Workflows & Skills

<!-- If you have other AI workflows or skills, list them here so the
     agent knows what automation is available.

     If you are just starting out, this section will be empty. That
     is fine. As you identify repetitive multi-step tasks (deploying,
     updating changelogs, running lint+test+commit sequences), create
     workflow files in `.agents/workflows/` and list them here.
     Workflows are one of the highest-leverage things you can build:
     a 10-line markdown file can automate a 5-minute manual process
     that you run multiple times per week.
-->

| Command | File | Purpose |
| --- | --- | --- |
| `/[workflow]` | `[path]` | [What it does] |
| `/[workflow]` | `[path]` | [What it does] |
| ... | ... | ... |

---

## 10. Quick Reference

<!-- A lookup table of key values, thresholds, or configuration
     that the agent will need to reference frequently. This prevents
     the agent from having to grep through config files for common values.
-->

| Metric / Value | Value | Config Location |
| --- | --- | --- |
| [Key setting] | [Value] | `[where it lives]` |
| [Key setting] | [Value] | `[where it lives]` |
| ... | ... | ... |

---

## 11. Common Development Tasks

<!-- Step-by-step recipes for the tasks you do most often. These are
     incredibly valuable because they prevent the agent from missing
     steps or doing things in the wrong order.

     Write these as numbered checklists. Include file paths.
-->

### [Task Name, e.g. "Adding a New API Endpoint"]

1. [Step one, including which file to modify]
2. [Step two]
3. [Step three]
4. ...

### [Task Name, e.g. "Adding a New Component"]

1. [Step one]
2. [Step two]
3. ...

### [Task Name, e.g. "Modifying Configuration Values"]

1. [Step one]
2. [Step two]
3. ...

---

## 12. Important Gotchas

<!-- This is the section that saves the most debugging time.
     Document every non-obvious behaviour, every trap, every
     "I spent 2 hours figuring out why this broke" moment.

     Number them so you can reference them in conversation
     (e.g. "see Gotcha #3").
-->

1. **[Short title].** [Explanation of the gotcha and what to do about it.]

2. **[Short title].** [Explanation.]

3. **[Short title].** [Explanation.]

<!-- Examples of gotchas worth documenting:
     - Functions that return null in edge cases
     - Methods with side effects that aren't obvious from the name
     - Values that can go negative / overflow / wrap unexpectedly
     - Guard clauses required on certain handlers
     - Import order dependencies
     - Environment-specific quirks (e.g. "PowerShell doesn't support &&")
     - Timing dependencies (e.g. "set X after Y, not before")
     - Values that look like they should be in one place but live elsewhere
-->

---

## 13. Skill Maintenance -- Keeping This Document Alive

<!-- ──────────────────────────────────────────────────────────
     WHY THIS SECTION EXISTS
     ──────────────────────────────────────────────────────────

     A project-context skill that never gets updated will slowly
     drift from reality. Within a few major features, the agent
     will be working from outdated information: missing systems,
     stale file paths, absent gotchas.

     The practice that makes this skill genuinely powerful is a
     deliberate review cycle. After completing a major piece of
     work, you ask the agent to audit this document against the
     current state of the codebase and propose targeted updates.

     This is a small time investment (10-15 minutes per review)
     that pays compounding returns. Each review:
       - Captures new gotchas while they're fresh in memory
       - Documents new systems before their design rationale fades
       - Removes stale information before it causes confusion
       - Adds new common-task recipes from work just completed
       - Grows the Quick Reference table with new config values

     Over months of development, the skill evolves from a basic
     project overview into a dense, battle-hardened knowledge base
     that makes every new session immediately productive.
     ──────────────────────────────────────────────────────────── -->

**This skill is a living document.** Its value grows with the project, but only if it is reviewed and updated regularly.

### When to Trigger a Review

Run a skill review after any of the following:

- **A major feature is completed** (new system, new module, significant refactor)
- **A new architectural pattern is introduced** (new module decomposition, new data flow)
- **A painful debugging session reveals a non-obvious gotcha**
- **Files are renamed, moved, or deleted** (file tree goes stale)
- **A new workflow or skill is added** (Section 9 needs updating)
- **Configuration values change** (Quick Reference table goes stale)
- **Roughly every 4-6 sessions**, even if nothing dramatic changed -- small drift accumulates

### How to Run a Review

Ask the agent:

> "Review the project-context skill against the current state of the codebase. Propose updates for my approval before writing anything."

The agent should then work through the following checklist and propose changes section by section. **The developer approves each change before it is written.**

### Review Checklist

| # | Check | Section(s) Affected |
| --- | --- | --- |
| 1 | **File tree accuracy.** Are all directories and key files still correctly listed? Have any been added, renamed, or removed? | Section 2 |
| 2 | **Architecture changes.** Has the module pattern, build pipeline, or dependency list changed? Any new external libraries? | Section 3 |
| 3 | **New systems.** Were any new systems introduced that deserve a deep-dive subsection? | Section 4 |
| 4 | **Changed systems.** Have any documented systems gained new methods, properties, or changed behaviour? | Section 4 |
| 5 | **New coding standards.** Were any new conventions established during recent work that should be codified? | Section 5 |
| 6 | **New patterns.** Were any new recurring patterns introduced (e.g. a new composition pattern, a new error handling approach)? | Section 6 |
| 7 | **Test changes.** Have test files, helpers, or running instructions changed? | Section 7 |
| 8 | **Quick Reference drift.** Have any key values, thresholds, or config locations changed? Any new ones worth adding? | Section 10 |
| 9 | **New common tasks.** Did the recent work establish a repeatable recipe that should be documented for next time? | Section 11 |
| 10 | **New gotchas.** Did any non-obvious behaviours, traps, or "I wasted time on this" moments surface? | Section 12 |

### After the Review

Once updates are approved and written, add an entry to the maintenance log below. This creates a lightweight history of how the skill has evolved, and helps you see at a glance when it was last reviewed.

### Maintenance Log

<!-- Add a row each time this skill is reviewed and updated.
     This is not a changelog for the project -- it is a changelog
     for this document itself. It helps you see at a glance
     whether the skill is being maintained or going stale.

     Format: date, what triggered the review, what changed.
-->

| Date | Trigger | Changes Made |
| --- | --- | --- |
| [YYYY-MM-DD] | [Initial creation] | [Populated all sections from scratch] |
| | | |

<!-- Example entries:
     | 2025-04-12 | Completed auth system    | Added Section 4.4 (Auth), 2 new gotchas, updated file tree |
     | 2025-05-03 | Migrated to Vite         | Rewrote Section 3 (Architecture), updated all import examples |
     | 2025-05-20 | Routine review (~6 sessions) | Fixed 3 stale file paths, added Quick Reference entries |
-->
