# Pre-Build Knowledge Capture Design

## Goal

Add a pre-build knowledge capture system to the software factory template so that research performed by `orchestrator` or `architect` is persisted and discoverable before implementation begins. This prevents downstream agents from relying on outdated model knowledge or re-researching topics that have already been investigated.

Also introduce a local planning skill (`.opencode/skills/planning/`) that replaces `superpowers:writing-plans` for orchestrator-driven flows, producing implementation plans that describe behavior and verification criteria without embedding production code snippets.

## Context

This design extends the existing software factory base design (`docs/superpowers/specs/2026-04-29-software-factory-base-design.md`). The factory defines:

- `orchestrator` as the primary agent that aligns, classifies, routes, and coordinates.
- `architect` as the owner of current-practice research and architecture decisions.
- `superpowers:writing-plans` as the canonical skill for multi-step implementation plans.
- `AGENTS.md` as the behavioral and operating rules document.

In the user's actual workflow, `orchestrator` performs research, writes plans, and drives implementation. The `planner` and `builder` agents are not separately dispatched. This design accommodates that reality while preserving the factory's agent model for teams that do use subagent dispatch.

## Problem Statement

### Research Is Ephemeral

When `orchestrator` or `architect` researches a new framework, library, API, or pattern, the findings exist only in the agent's context window. Once the plan is written, the sources, tradeoffs, version-specific caveats, and rejected alternatives are lost. If implementation hits an edge case, the working agent must re-research or guess, often using outdated training data.

### Plans Contain Production Code Snippets

The installed `superpowers:writing-plans` skill mandates "complete code in every step." In practice this causes:

- Copy-paste errors when snippets are transplanted into files with different imports, types, or naming conventions.
- Lint errors and style mismatches because the plan author does not see the target file's exact context.
- Reduced builder autonomy — agents transcribe instead of understanding and implementing.

## Solution Overview

Two coordinated changes:

1. **Pre-build knowledge capture** — After any external research, before writing the implementation plan, persist findings to `docs/research/<topic>.md` and to Supermemory.
2. **Local planning skill** — A factory-local skill that produces behavior-focused plans without production code snippets, while preserving integration with `superpowers:subagent-driven-development` and `superpowers:executing-plans`.

## Pre-Build Knowledge Capture

### Trigger

Knowledge capture is triggered automatically when `orchestrator` or `architect` performs external research (web search, Context7 MCP, official documentation fetch, or similar). It happens **after** research completes and **before** the implementation plan is written.

If the topic is already covered by an existing `docs/research/<topic>.md` file and the findings have not materially changed, the agent references the existing doc instead of rewriting it.

### Check Existing Knowledge First

Before beginning new research, the agent must:

1. Search `docs/research/` for files matching the topic.
2. Query Supermemory for memories tagged with `research` and relevant topic keywords.
3. If current findings are found, read them and skip re-research unless the user explicitly asks for fresh research or the topic has evolved (new version, new approach).

### Research Note Format

Each research note is a markdown file in `docs/research/` following this template:

```markdown
# Topic: [Name]

**Date:** YYYY-MM-DD
**Agent:** orchestrator (or architect)
**Status:** current | superseded-by: docs/research/<newer-topic>.md

**Sources:**
- [URL or doc name]
- [URL or doc name]

**Key Findings:**
- [Bullet points of what was learned]

**Decisions:**
- [What was chosen and why]
- [What was rejected and why]

**Caveats / Version Notes:**
- [Version-specific behavior or limitations]
- [Breaking changes or deprecation risks]

**Related Research:**
- [docs/research/other-topic.md]
```

**File naming:** `docs/research/<kebab-case-topic>.md`

Examples:
- `docs/research/nextjs-app-router.md`
- `docs/research/drizzle-orm-migrations.md`
- `docs/research/better-auth-oauth.md`

### Supermemory Sync

After writing the research note, store a condensed version in Supermemory:

- **Content:** Summary of key findings, decisions, and caveats (2-5 sentences).
- **Type:** `research`
- **Tags:** `research`, `topic:<kebab-case-name>`, `project:<project-name>`, `date:YYYY-MM-DD`
- **Scope:** `project` (project-specific research) or `user` (reusable cross-project patterns)

Example Supermemory query for the agent before researching:
```
mode: search
query: "research topic:nextjs-app-router"
type: research
scope: project
```

### Plan Integration

Every implementation plan produced by the local `planning` skill includes a `Research:` section in the header:

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Research:**
- docs/research/nextjs-app-router.md
- docs/research/drizzle-orm-migrations.md

---
```

The implementer (subagent or orchestrator) must read the listed research docs before starting implementation.

### Maintenance

- When a research note becomes outdated, update it or mark it `superseded-by:` a newer note.
- The `maintainer` agent checks `docs/research/` for stale notes (e.g., references to deprecated versions) during scheduled maintenance.

## Local Planning Skill

### Purpose

Provide a planning skill tailored to the orchestrator-driven flow where plans are consumed by the same agent (or closely coordinated subagents) that wrote them. Plans describe **what** to build and **how to verify it**, not **the exact code** to write.

### Relationship to Superpowers

This skill is **not** a replacement for the entire Superpowers planning layer. It is a local override for the plan-writing step only. All other Superpowers skills remain canonical:

- `superpowers:brainstorming` — still used for vague/design-heavy prompts.
- `superpowers:subagent-driven-development` — still used for task-by-task execution.
- `superpowers:executing-plans` — still used for inline execution.
- `superpowers:test-driven-development` — still used for feature/bug implementation discipline.
- `superpowers:verification-before-completion` — still required before claiming completion.

### Plan Document Header

Same header as `superpowers:writing-plans`, plus the `Research:` section:

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Research:**
- [docs/research/topic.md]

---
```

### Task Structure

Each task contains:

- **Files:** Exact paths to create, modify, or delete.
- **Behavior:** What the code should do (function signatures, types, data flow, business logic).
- **Verification:** How to prove it works (tests, commands, expected output).
- **Pseudocode:** Allowed for complex algorithms. Not copy-pasteable production code.

**What a task step looks like:**

```markdown
### Task 1: Add user authentication middleware

**Files:**
- Create: `src/middleware/auth.ts`
- Modify: `src/app/layout.tsx` (register middleware)
- Test: `tests/middleware/auth.test.ts`

- [ ] **Step 1: Write the failing test**

Define a test that asserts unauthenticated requests to `/dashboard` are redirected to `/login`.
Test path: `tests/middleware/auth.test.ts`
Expected behavior: Request without session cookie returns 302 to `/login`.

- [ ] **Step 2: Implement middleware**

Create `src/middleware/auth.ts`.
Export a default function that:
- Reads the session cookie from the request.
- If absent, returns a 302 redirect response to `/login`.
- If present, calls `next()`.

- [ ] **Step 3: Register middleware**

Modify `src/app/layout.tsx` to import and apply the auth middleware to the dashboard route.

- [ ] **Step 4: Run tests**

Run: `npm test tests/middleware/auth.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add src/middleware/auth.ts src/app/layout.tsx tests/middleware/auth.test.ts
git commit -m "feat: add auth middleware for dashboard"
```
```

**What a task step does NOT look like:**

```markdown
- [ ] **Step 2: Implement middleware**

```typescript
// src/middleware/auth.ts
import { NextResponse } from 'next/server';

export default function middleware(request: Request) {
  const session = request.cookies.get('session');
  if (!session) {
    return NextResponse.redirect('/login');
  }
  return NextResponse.next();
}
```
```

The above is forbidden. The plan must not contain production code that can be copy-pasted.

### Test Code in Plans

Test code **is** allowed in plans because tests are the specification. The implementer should still adapt the test to the project's existing test conventions (imports, helpers, matchers) rather than copying verbatim.

### No Placeholders

Same rule as `superpowers:writing-plans`:

- No "TBD", "TODO", "implement later", "fill in details".
- No "Add appropriate error handling" without specifying what errors and how.
- No "Write tests for the above" without actual test definitions.
- No "Similar to Task N" — repeat the behavior description if needed.

### File Mapping

Before defining tasks, map out files:

```markdown
## File Map

- `src/middleware/auth.ts` — New. Validates session cookie and redirects unauthenticated users.
- `src/app/layout.tsx` — Modify. Register auth middleware on dashboard routes.
- `tests/middleware/auth.test.ts` — New. Tests redirect behavior and authenticated pass-through.
```

### Self-Review

After writing the plan, run the same checks as `superpowers:writing-plans`:

1. **Spec coverage:** Every requirement in the spec maps to a task.
2. **Placeholder scan:** No red flags.
3. **Type consistency:** Function names, types, and property names match across tasks.
4. **Research references:** Every external dependency or pattern is backed by a `docs/research/` note.

### Execution Handoff

Identical to `superpowers:writing-plans`:

> "Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Two execution options:
>
> 1. Subagent-Driven (recommended) — dispatch a fresh subagent per task.
> 2. Inline Execution — execute tasks in this session.
>
> Which approach?"

## Agent Instruction Updates

### `AGENTS.md`

Add a new subsection under "Research Before New Architecture":

```markdown
### Pre-Build Knowledge Capture

After completing external research and before writing an implementation plan, the researching agent must:

1. Check `docs/research/` and Supermemory for existing findings on the topic.
2. If new or materially different, write `docs/research/<topic>.md` using the research note template.
3. Store a condensed summary in Supermemory with tags `research`, `topic:<name>`, and `date:YYYY-MM-DD`.
4. Reference relevant research notes in the implementation plan's `Research:` section.
```

### `.opencode/agents/orchestrator.md`

Update the routing section:

```markdown
## Routing

- New feature: align if vague, architect if new design is involved, load local `planning` skill for multi-step plans, builder, tester, reviewer, documenter when needed.
- For multi-step approved work, load the local `planning` skill instead of `superpowers:writing-plans`.
```

Add a planning rule:

```markdown
### Planning

When writing implementation plans:
- Load the local `.opencode/skills/planning/SKILL.md`.
- Plans describe behavior, interfaces, and verification criteria.
- Plans do not contain production code snippets.
- Reference `docs/research/<topic>.md` for any researched topics.
```

### `.opencode/agents/architect.md`

Add a research completion rule:

```markdown
After completing research, write findings to `docs/research/<topic>.md` and store a condensed version in Supermemory before returning recommendations or architecture decisions.
```

## Directory Structure

New files and directories:

```text
docs/
  research/                           # Research notes (created on demand)
  superpowers/
    specs/
      2026-04-29-pre-build-knowledge-capture.md  # This spec
.opencode/
  skills/
    planning/
      SKILL.md                        # Local planning skill
```

`docs/research/` starts empty. Research notes are created when topics are first researched.

## Success Criteria

- [ ] `AGENTS.md` includes the pre-build knowledge capture rule.
- [ ] `.opencode/agents/orchestrator.md` routes planning through the local `planning` skill.
- [ ] `.opencode/agents/architect.md` mandates writing research notes after research.
- [ ] `.opencode/skills/planning/SKILL.md` exists and defines behavior-focused plans without production code snippets.
- [ ] `docs/research/` directory exists (can be empty initially).
- [ ] Research note template is documented in the `planning` skill.
- [ ] Plans produced by the skill include a `Research:` section referencing relevant `docs/research/` notes.
- [ ] The skill integrates cleanly with `superpowers:subagent-driven-development` and `superpowers:executing-plans` for execution handoff.
