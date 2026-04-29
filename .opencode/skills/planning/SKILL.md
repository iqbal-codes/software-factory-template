# Skill: planning

# Planning

## Overview

Write behavior-focused implementation plans that describe **what** to build and **how to verify it**, not **the exact code** to write. Assume the implementer is a skilled developer who knows the codebase but needs clear direction on behavior, interfaces, and verification.

**Announce at start:** "I'm using the local planning skill to create the implementation plan."

**Save plans to:** `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`
- (User preferences for plan location override this default)

## Relationship to Superpowers

This skill is a local override for the plan-writing step only. All other Superpowers skills remain canonical:

- `superpowers:brainstorming` — still used for vague/design-heavy prompts.
- `superpowers:subagent-driven-development` — still used for task-by-task execution.
- `superpowers:executing-plans` — still used for inline execution.
- `superpowers:test-driven-development` — still used for feature/bug implementation discipline.
- `superpowers:verification-before-completion` — still required before claiming completion.

## Scope Check

If the spec covers multiple independent subsystems, it should have been broken into sub-project specs during brainstorming. If it wasn't, suggest breaking this into separate plans — one per subsystem. Each plan should produce working, testable software on its own.

## File Mapping

Before defining tasks, map out which files will be created or modified and what each one is responsible for.

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- Prefer smaller, focused files over large ones that do too much.
- Files that change together should live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Bite-Sized Task Granularity

**Each step is one action (2-5 minutes):**
- "Write the failing test" — step
- "Run it to make sure it fails" — step
- "Implement the minimal code to make the test pass" — step
- "Run the tests and make sure they pass" — step
- "Commit" — step

## Plan Document Header

**Every plan MUST start with this header:**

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

The `Research:` section lists relevant `docs/research/<topic>.md` files that the implementer must read before starting implementation. If no research was needed, write `None`.

## Task Structure

Each task contains:

- **Files:** Exact paths to create, modify, or delete.
- **Behavior:** What the code should do (function signatures, types, data flow, business logic).
- **Verification:** How to prove it works (tests, commands, expected output).
- **Pseudocode:** Allowed for complex algorithms. Not copy-pasteable production code.

### What a task step looks like

```markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.ts`
- Modify: `exact/path/to/existing.ts:123-145`
- Test: `tests/exact/path/to/test.ts`

- [ ] **Step 1: Write the failing test**

Define a test that asserts [specific behavior].
Test path: `tests/path/test.ts`
Expected behavior: [What should happen when the test runs before implementation exists].

- [ ] **Step 2: Implement the behavior**

Create or modify the file to satisfy the test.
Required behavior:
- [Specific behavioral requirement 1]
- [Specific behavioral requirement 2]
- [Interface or signature definition]

- [ ] **Step 3: Run tests**

Run: [exact command]
Expected: PASS

- [ ] **Step 4: Commit**

```bash
git add [files]
git commit -m "[conventional commit message]"
```
```

### What a task step does NOT look like

```markdown
- [ ] **Step 2: Implement the behavior**

```typescript
import { something } from 'somewhere';

export function doThing(input: string): string {
  return input.toUpperCase();
}
```
```

**Production code snippets are forbidden.** The plan must not contain copy-pasteable implementation code.

### Test Code in Plans

Test code **is** allowed in plans because tests are the specification. The implementer should still adapt the test to the project's existing test conventions (imports, helpers, matchers) rather than copying verbatim.

## No Placeholders

Every step must contain the actual content an engineer needs. These are **plan failures** — never write them:

- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "add validation" / "handle edge cases" (without specifying what errors and how)
- "Write tests for the above" (without actual test definitions)
- "Similar to Task N" — repeat the behavior description if needed
- Steps that describe what to do without showing how (except for implementation steps, which describe behavior instead of code)
- References to types, functions, or methods not defined in any task

## Research Note Template

When research is performed, write findings to `docs/research/<kebab-case-topic>.md`:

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

After writing the note, store a condensed summary in Supermemory:
- **Type:** `research`
- **Tags:** `research`, `topic:<kebab-case-name>`, `project:<project-name>`, `date:YYYY-MM-DD`
- **Scope:** `project` or `user`

## Self-Review

After writing the complete plan, check:

1. **Spec coverage:** Every requirement in the spec maps to a task.
2. **Placeholder scan:** No red flags from the "No Placeholders" section.
3. **Type consistency:** Function names, types, and property names match across tasks.
4. **Research references:** Every external dependency or pattern is backed by a `docs/research/` note.
5. **No production code:** No copy-pasteable implementation code exists in the plan.

If you find issues, fix them inline.

## Execution Handoff

After saving the plan, offer execution choice:

> "Plan complete and saved to `docs/superpowers/plans/<filename>.md`. Two execution options:
>
> 1. Subagent-Driven (recommended) — dispatch a fresh subagent per task.
> 2. Inline Execution — execute tasks in this session.
>
> Which approach?"

**If Subagent-Driven chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:subagent-driven-development
- Fresh subagent per task + two-stage review

**If Inline Execution chosen:**
- **REQUIRED SUB-SKILL:** Use superpowers:executing-plans
- Batch execution with checkpoints for review
