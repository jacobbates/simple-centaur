# Simple Centaur

Two markdown files that turn an AI coding agent into a reliable development partner instead of a "prompt and pray" coin flip.

No frameworks, no dependencies, no vendor lock-in. Just a couple of markdown skill files you drop into your project to gain some immediate workflow structure.

---

## The Problem

When you start a new AI coding session, the agent typically knows nothing about your project. Without structure, it can:

- Waste time re-exploring your codebase
- Propose changes that conflict with your architecture
- Introduce patterns inconsistent with your existing code
- Make design decisions that belong to you
- Lose all context when the session times out

This is two files you can utilise to help solve that.

---

## The Toolkit

### 1. [Project Context](project-context.md)

A structured template for documenting your project so that any AI agent can be productive from message one. Covers architecture, coding standards, key systems, common tasks, gotchas, and more.

**What it does:** You fill it in once, update it as your project grows, and load it at the start of every AI session. The agent immediately understands your codebase, your conventions, and your boundaries.

**Key feature:** A built-in maintenance cycle (Section 13) that keeps the document accurate as your project evolves. This is what makes it a compounding asset instead of a one-off doc that goes stale.

### 2. [Feature Spec](feature-spec.md)

A methodology and template for writing structured specifications that an AI agent executes phase by phase, under your supervision.

**What it does:** You co-author a spec with the agent (design stage), then hand it back for phased implementation (execution stage). The agent works one phase at a time, stops for your review between phases, and logs any deviations from the plan.

**Key features:**

- **Phase-gated execution** prevents cascading regressions
- **Status tracker** acts as a save file across sessions
- **Deviation log** creates an auditable record of design decisions
- **Scaling guidance** for light (1-page), standard (3-8 page), and full (8+ page) specs

---

## Quick Start

### Option A: Full Toolkit

Copy both files into your project:

```
your-project/
  .agents/
    skills/
      project-context/
        SKILL.md          <-- copy project-context.md here, rename to SKILL.md
      feature-spec/
        SKILL.md          <-- copy feature-spec.md here, rename to SKILL.md
```

### Option B: Start with Project Context Only

If you want to try one file first, start with [project-context.md](project-context.md) for a quick value add:

1. Copy it to `.agents/skills/project-context/SKILL.md` in your project
2. Fill in Sections 1-3 (Project Overview, File Tree, Architecture)
3. Fill in Rules of Engagement #3 (your protected design territory)
4. Start your next AI session with: _"Read the project context skill at .agents/skills/project-context/SKILL.md"_

Co-author it with your AI and you can quickly get a solid foundation to build upon.

### Option C: Start with Feature Spec Only

If you already have a feature to build:

1. Read Part 1 of [feature-spec.md](feature-spec.md) to understand the workflow (10 minutes)
2. Copy the template from Part 3 into `roadmap/feature_name.md`
3. Use the Stage 1 prompt from Part 2 to co-author the spec with your agent

---

## How They Work Together

The two files are complementary:

| File                   | Purpose                                                  | When to read            |
| ---------------------- | -------------------------------------------------------- | ----------------------- |
| **project-context.md** | Gives the agent a persistent mental map of your codebase | Start of every session  |
| **feature-spec.md**    | Gives the agent a mission-specific execution plan        | When building a feature |

The feature spec references coding standards and patterns defined in the project context. Together they form a complete briefing: "here is the project, and here is what we are building today."

You can use either file independently, but they're effective together.

---

## Who This Is For

- **Solo developers** using AI coding agents (Cursor, Copilot, Claude, Gemini, or similar)
- **Small teams** where one person drives AI-assisted development
- **Anyone tired of repeating themselves** to an agent every session
- **Anyone who has been burned** by an agent going rogue on a complex feature

## Who This Is NOT For

- Teams with existing Agile/Scrum infrastructure (these skills are optimized for the solo-to-small-team workflow)
- Projects that are entirely greenfield with no established patterns yet (fill in the project context as patterns emerge)

---

## Tool Compatibility

These are plain markdown files. They work with any AI coding tool that can read files from your project:

- Cursor
- GitHub Copilot (Workspace mode)
- Claude Code / Claude in IDE extensions
- Gemini Code Assist
- Windsurf
- Cline / Roo Code
- Any tool that supports `.agents/skills/` or custom instructions

No configuration, no plugins, no API keys. If the tool can read a `.md` file, it can use these.

---

## Directory Structure

This repo is intentionally minimal:

```
README.md              <-- You are here
project-context.md     <-- Template: project-wide AI context
feature-spec.md        <-- Template: spec-driven feature development
LICENSE                <-- MIT
```

Both files contain detailed inline guidance (in HTML comments) explaining what each section does and how to fill it in. The comments are visible to AI tools but invisible in rendered markdown previews.

---

## The Philosophy

These templates are built on a "centaur" development model: human strategic oversight paired with AI tactical execution. The human decides _what_ to build and _why_. The agent handles _how_, within boundaries you define.

Five principles drive the design:

1. **The spec is a save file.** Progress persists in the document, not in the agent's context window. Sessions can end and resume cleanly.
2. **Phase-gated execution.** The agent works one phase at a time and stops for your review. Regressions are caught early, not compounded.
3. **The human is a velocity multiplier.** Your subjective judgement between phases prevents the silent errors that autonomous agents accumulate.
4. **Subsidized rigor.** The agent co-authors the spec with you. Structured planning docs at AI speed, with solo-dev overhead.
5. **Deviations are a living ledger.** When reality differs from the plan, the change is proposed, approved, and logged. Design decisions are auditable.

---

## Contributing

These templates are based on patterns I've found helpful on my own projects, from small config changes to larger specifications. They've been kept intentionally simple and flexible, so feel free to modify them to fit your own workflow. Shared as is on the off chance they help someone else.

AI co-authored these templates.

---

## License

[MIT](LICENSE)
