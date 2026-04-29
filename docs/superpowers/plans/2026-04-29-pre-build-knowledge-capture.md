# Pre-Build Knowledge Capture Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add pre-build knowledge capture and a local behavior-focused planning skill to the software factory template.

**Architecture:** Create a `docs/research/` directory for persisted research notes, a `.opencode/skills/planning/SKILL.md` that defines behavior-focused plans, and update agent instructions in `AGENTS.md`, `orchestrator.md`, and `architect.md` to enforce the new workflow.

**Tech Stack:** Markdown, OpenCode agent/skill conventions

**Research:**
- docs/superpowers/specs/2026-04-29-pre-build-knowledge-capture.md

---

## File Map

- `docs/research/` — New directory. Holds persisted research notes created on demand.
- `.opencode/skills/planning/SKILL.md` — New. Defines the local planning skill with behavior-focused tasks, no production code snippets, and integration with execution sub-skills.
- `AGENTS.md` — Modify. Add pre-build knowledge capture rule under "Research Before New Architecture".
- `.opencode/agents/orchestrator.md` — Modify. Update routing to use local `planning` skill; add planning rules section.
- `.opencode/agents/architect.md` — Modify. Add research completion rule.

## Task 1: Create docs/research directory

**Files:**
- Create: `docs/research/.gitkeep`

- [ ] **Step 1: Create directory**

Create `docs/research/` and add a `.gitkeep` file so the empty directory is tracked by git.

- [ ] **Step 2: Verify**

Check that `docs/research/` exists and contains `.gitkeep`.

- [ ] **Step 3: Commit**

```bash
git add docs/research/.gitkeep
git commit -m "feat: add docs/research directory for knowledge capture"
```

## Task 2: Create local planning skill

**Files:**
- Create: `.opencode/skills/planning/SKILL.md`

- [ ] **Step 1: Write skill file**

Create `.opencode/skills/planning/SKILL.md` with the full local planning skill content.
The skill must include:
- Purpose statement
- Relationship to Superpowers (explicitly notes it replaces only the plan-writing step)
- Plan document header format with `Research:` section
- Task structure rules: files, behavior, verification, pseudocode allowed
- Explicit prohibition of production code snippets in plans
- Test code allowed (tests are the spec)
- No placeholders rule
- File mapping requirement
- Self-review checklist (spec coverage, placeholders, type consistency, research references)
- Execution handoff to subagent-driven-development or executing-plans
- Research note template

- [ ] **Step 2: Verify**

Read the file back and confirm all sections are present and consistent with the spec.

- [ ] **Step 3: Commit**

```bash
git add .opencode/skills/planning/SKILL.md
git commit -m "feat: add local planning skill for behavior-focused plans"
```

## Task 3: Update AGENTS.md

**Files:**
- Modify: `AGENTS.md`

- [ ] **Step 1: Insert knowledge capture rule**

Under the "Research Before New Architecture" section, add a new subsection titled "Pre-Build Knowledge Capture" with the four-step rule:
1. Check `docs/research/` and Supermemory for existing findings.
2. If new or materially different, write `docs/research/<topic>.md` using the research note template.
3. Store a condensed summary in Supermemory with tags `research`, `topic:<name>`, `date:YYYY-MM-DD`.
4. Reference relevant research notes in the implementation plan's `Research:` section.

- [ ] **Step 2: Verify**

Read `AGENTS.md` and confirm the new subsection is present and correctly formatted.

- [ ] **Step 3: Commit**

```bash
git add AGENTS.md
git commit -m "docs: add pre-build knowledge capture rule to AGENTS.md"
```

## Task 4: Update orchestrator agent

**Files:**
- Modify: `.opencode/agents/orchestrator.md`

- [ ] **Step 1: Update routing section**

In the routing section, change:
- "Route multi-step approved work to `planner`." to reference the local `planning` skill.
- Update the "New feature" bullet to say "load local `planning` skill for multi-step plans" instead of routing to planner.

- [ ] **Step 2: Add planning rules section**

Add a new section after routing:
```markdown
### Planning

When writing implementation plans:
- Load the local `.opencode/skills/planning/SKILL.md`.
- Plans describe behavior, interfaces, and verification criteria.
- Plans do not contain production code snippets.
- Reference `docs/research/<topic>.md` for any researched topics.
```

- [ ] **Step 3: Verify**

Read the file and confirm routing and planning sections are updated correctly.

- [ ] **Step 4: Commit**

```bash
git add .opencode/agents/orchestrator.md
git commit -m "docs: update orchestrator to use local planning skill"
```

## Task 5: Update architect agent

**Files:**
- Modify: `.opencode/agents/architect.md`

- [ ] **Step 1: Add research completion rule**

After the existing research responsibilities, add:
```markdown
After completing research, write findings to `docs/research/<topic>.md` and store a condensed version in Supermemory before returning recommendations or architecture decisions.
```

- [ ] **Step 2: Verify**

Read the file and confirm the new rule is present.

- [ ] **Step 3: Commit**

```bash
git add .opencode/agents/architect.md
git commit -m "docs: add research completion rule to architect"
```

## Task 6: Verify success criteria

**Files:**
- Read: `AGENTS.md`
- Read: `.opencode/agents/orchestrator.md`
- Read: `.opencode/agents/architect.md`
- Read: `.opencode/skills/planning/SKILL.md`
- List: `docs/research/`

- [ ] **Step 1: Check all success criteria**

Confirm:
1. `AGENTS.md` includes pre-build knowledge capture rule.
2. `.opencode/agents/orchestrator.md` routes planning through local `planning` skill.
3. `.opencode/agents/architect.md` mandates writing research notes after research.
4. `.opencode/skills/planning/SKILL.md` exists and defines behavior-focused plans without production code snippets.
5. `docs/research/` directory exists.
6. Research note template is documented in the `planning` skill.
7. Plans produced by the skill include a `Research:` section.
8. The skill integrates cleanly with `superpowers:subagent-driven-development` and `superpowers:executing-plans`.

- [ ] **Step 2: Commit**

```bash
git commit --allow-empty -m "chore: verify pre-build knowledge capture success criteria"
```

## Execution Handoff

Plan complete and saved to `docs/superpowers/plans/2026-04-29-pre-build-knowledge-capture.md`. Proceeding with inline execution.