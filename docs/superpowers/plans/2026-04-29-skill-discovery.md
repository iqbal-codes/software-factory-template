# Skill Discovery and Delegation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Integrate skill discovery into bootstrap and feature workflows, and add skill delegation to subagent dispatch.

**Architecture:** Update agent instructions, workflow docs, and `opencode.jsonc` to enforce skill discovery at bootstrap and dynamic discovery during implementation, plus mandatory `Required Skills:` sections in delegation context.

**Tech Stack:** Markdown, OpenCode conventions

**Research:**
- docs/superpowers/specs/2026-04-29-skill-discovery.md

---

## File Map

- `AGENTS.md` — Modify. Add skill discovery + delegation rules under "Skill-Aware Routing".
- `.opencode/agents/orchestrator.md` — Modify. Add skill check rule, delegation section with `Required Skills:`.
- `.opencode/agents/architect.md` — Modify. Add skill discovery after stack research.
- `opencode.jsonc` — Modify. Add `skills.installed` array.
- `docs/workflows/new-project-bootstrap.md` — Modify. Add skill discovery step.
- `docs/workflows/development-lifecycle.md` — Modify. Add skill check to feature flow.

## Task 1: Update AGENTS.md

**Files:**
- Modify: `AGENTS.md`

- [ ] **Step 1: Add skill discovery and delegation rules**

Under "Skill-Aware Routing", add a new subsection:

```markdown
### Skill Discovery

Before implementing with a technology, check `opencode.jsonc` skills section. If no relevant skill is listed, discover available skills using `find-skills`. Present findings to the user before installing.

When delegating to subagents, always include a `Required Skills:` section listing all skills relevant to the task.
```

Also update the "Local factory skills" list to mention `find-skills` as a discoverable skill.

- [ ] **Step 2: Verify**

Read `AGENTS.md` and confirm the new subsection is present and correctly placed.

- [ ] **Step 3: Commit**

```bash
git add AGENTS.md
git commit -m "docs: add skill discovery and delegation rules to AGENTS.md"
```

## Task 2: Update orchestrator agent

**Files:**
- Modify: `.opencode/agents/orchestrator.md`

- [ ] **Step 1: Add skill check rule to core rules**

Add to core rules:
```markdown
- When dispatching work to subagents, include a `Required Skills:` section listing all skills relevant to the task.
- Before planning implementation, check `opencode.jsonc` for skills covering the technologies involved. Discover and install if missing.
```

- [ ] **Step 2: Add delegation section**

After the routing section, add:

```markdown
## Delegation

When dispatching to subagents:
- Include `Required Skills:` listing relevant skills from `opencode.jsonc`.
- Include `Research:` listing relevant `docs/research/` notes.
- Subagents must load listed skills before acting.
```

- [ ] **Step 3: Verify**

Read the file and confirm routing, planning, and delegation sections are updated.

- [ ] **Step 4: Commit**

```bash
git add .opencode/agents/orchestrator.md
git commit -m "docs: update orchestrator with skill delegation rules"
```

## Task 3: Update architect agent

**Files:**
- Modify: `.opencode/agents/architect.md`

- [ ] **Step 1: Add skill discovery rule**

After the stack research paragraph, add:

```markdown
After finalizing stack selection, discover relevant skills with `npx skills find`. Present findings to the user. Install selected skills and record them in `opencode.jsonc` before completing bootstrap.
```

- [ ] **Step 2: Verify**

Read the file and confirm the new rule is present.

- [ ] **Step 3: Commit**

```bash
git add .opencode/agents/architect.md
git commit -m "docs: add skill discovery rule to architect"
```

## Task 4: Update opencode.jsonc

**Files:**
- Modify: `opencode.jsonc`

- [ ] **Step 1: Add skills section**

Add a `skills` section to `opencode.jsonc`:

```jsonc
{
  "skills": {
    "installed": []
  }
}
```

Place it near the top-level, after any existing schema reference but before agent definitions.

- [ ] **Step 2: Verify**

Read `opencode.jsonc` and confirm the section is valid JSONC.

- [ ] **Step 3: Commit**

```bash
git add opencode.jsonc
git commit -m "config: add skills.installed section to opencode.jsonc"
```

## Task 5: Update new-project-bootstrap workflow

**Files:**
- Modify: `docs/workflows/new-project-bootstrap.md`

- [ ] **Step 1: Add skill discovery step**

Insert a new step after stack selection:

```markdown
5. Discover and install relevant skills for the chosen stack. Record in `opencode.jsonc`.
```

Adjust subsequent step numbers if needed.

- [ ] **Step 2: Verify**

Read the file and confirm the step is present.

- [ ] **Step 3: Commit**

```bash
git add docs/workflows/new-project-bootstrap.md
git commit -m "docs: add skill discovery step to bootstrap workflow"
```

## Task 6: Update development-lifecycle workflow

**Files:**
- Modify: `docs/workflows/development-lifecycle.md`

- [ ] **Step 1: Add skill check to feature flow**

Under the new feature or planned work section, add:

```markdown
Before implementation, check `opencode.jsonc` for relevant skills. Discover and install if missing. When delegating, pass skill list to subagents.
```

- [ ] **Step 2: Verify**

Read the file and confirm the addition is present.

- [ ] **Step 3: Commit**

```bash
git add docs/workflows/development-lifecycle.md
git commit -m "docs: add skill check to development lifecycle workflow"
```

## Task 7: Verify success criteria

**Files:**
- Read: `AGENTS.md`
- Read: `.opencode/agents/orchestrator.md`
- Read: `.opencode/agents/architect.md`
- Read: `opencode.jsonc`
- Read: `docs/workflows/new-project-bootstrap.md`
- Read: `docs/workflows/development-lifecycle.md`

- [ ] **Step 1: Check all success criteria**

Confirm:
1. `AGENTS.md` includes skill discovery and delegation rules.
2. `.opencode/agents/orchestrator.md` includes `Required Skills:` in delegation context.
3. `.opencode/agents/architect.md` mandates skill discovery after stack research.
4. `opencode.jsonc` contains a `skills.installed` array.
5. `docs/workflows/new-project-bootstrap.md` includes skill discovery step.
6. `docs/workflows/development-lifecycle.md` includes skill check in feature flow.

- [ ] **Step 2: Commit**

```bash
git commit --allow-empty -m "chore: verify skill discovery and delegation success criteria"
```
