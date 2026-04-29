# Skill Discovery and Delegation Design

## Goal

Integrate skill discovery into the software factory workflow so that:
1. Relevant agent skills are discovered and installed based on the project's tech stack.
2. When orchestrator delegates work to subagents, the subagents receive the list of skills they should load.

This prevents agents from working without domain-specific guidance and ensures consistent skill usage across the team.

## Context

This design extends the existing software factory base design and the pre-build knowledge capture design. The factory defines:

- `orchestrator` as the primary agent that aligns, classifies, routes, and coordinates.
- `architect` as the owner of current-practice research and architecture decisions.
- `find-skills` as a skill that searches the open agent skills ecosystem via `npx skills find`.

## Problem Statement

### Agents Work Without Relevant Skills

When a project uses Next.js + shadcn/ui + Drizzle ORM, the agents implementing features may not know that skills exist for these technologies. They fall back to generic knowledge or outdated training data, leading to:

- Suboptimal patterns (e.g., not using React Server Components correctly).
- Reinventing conventions already documented in skills (e.g., shadcn/ui component patterns).
- Inconsistent code style across features.

### Delegation Context Is Incomplete

When `orchestrator` dispatches a task to `builder` or `tester`, the task description often lacks guidance on which skills to load. The subagent may:

- Miss relevant skills entirely.
- Load wrong or outdated skills.
- Waste time rediscovering patterns already captured in installed skills.

## Solution Overview

Two coordinated changes:

1. **Skill Discovery** — At bootstrap time and dynamically during implementation, discover and install relevant skills using `find-skills`. Track installed skills in `opencode.jsonc`.
2. **Skill Delegation** — When orchestrator dispatches work to subagents, include a `Required Skills:` section in the task context so subagents load the correct skills before acting.

## Skill Discovery

### Trigger

Skill discovery is triggered in two scenarios:

**Bootstrap Time:**
After the architect finalizes the stack selection, before completing project bootstrap.

**Dynamic (During Implementation):**
When a plan or task introduces a technology not already covered by an installed skill.

### Discovery Procedure

The agent performing discovery must:

1. Check `opencode.jsonc` skills section for already-installed skills.
2. Run `npx skills find <tech-name>` for each technology in the stack or task.
3. Present findings to the user with:
   - Skill name and description
   - Install command: `npx skills add <owner/repo@skill>`
   - Link to learn more
4. Install selected skills with user approval.
5. Update `opencode.jsonc` skills section to record installed skills.

### User Approval

Never auto-install skills without user confirmation. Present options and wait for approval.

### Tracking

Installed skills are tracked in `opencode.jsonc`:

```jsonc
{
  "skills": {
    "installed": [
      "superpowers:brainstorming",
      "nextjs-app-router-patterns",
      "shadcn-ui",
      "drizzle-orm",
      "playwright-best-practices"
    ]
  }
}
```

This becomes the source of truth for what skills the project uses.

## Skill Delegation

### When to Include Required Skills

Every time `orchestrator` dispatches work to a subagent via the task tool or in a plan's task description, the context must include a `Required Skills:` section.

### Required Skills Section Format

```markdown
**Required Skills:**
- superpowers:test-driven-development
- nextjs-app-router-patterns
- shadcn-ui

**Research:**
- docs/research/nextjs-app-router.md

**Goal:** [Task description]
```

### Subagent Responsibility

Subagents must:
1. Read the `Required Skills:` section before acting.
2. Load each listed skill using the skill tool.
3. Follow the skill's guidance when implementing.

## Agent Instruction Updates

### `AGENTS.md`

Add a new subsection under "Skill-Aware Routing":

```markdown
### Skill Discovery

Before implementing with a technology, check `opencode.jsonc` skills section. If no relevant skill is listed, discover available skills using `find-skills`. Present findings to the user before installing.

When delegating to subagents, always include a `Required Skills:` section listing all skills relevant to the task.
```

Update "Local factory skills" list to include `find-skills` (if it's not already there, note it as a Superpowers skill that should be loaded when needed).

### `.opencode/agents/orchestrator.md`

Add to core rules:
```markdown
- When dispatching work to subagents, include a `Required Skills:` section listing all skills relevant to the task.
- Before planning implementation, check `opencode.jsonc` for skills covering the technologies involved. Discover and install if missing.
```

Add a delegation section:
```markdown
## Delegation

When dispatching to subagents:
- Include `Required Skills:` listing relevant skills from `opencode.jsonc`.
- Include `Research:` listing relevant `docs/research/` notes.
- Subagents must load listed skills before acting.
```

### `.opencode/agents/architect.md`

Add after stack research:
```markdown
After finalizing stack selection, discover relevant skills with `npx skills find`. Present findings to the user. Install selected skills and record them in `opencode.jsonc` before completing bootstrap.
```

### `opencode.jsonc`

Add a `skills` section to the configuration:

```jsonc
{
  "skills": {
    "installed": []
  }
}
```

This section is populated during bootstrap and updated as new skills are discovered.

## Workflow Updates

### `docs/workflows/new-project-bootstrap.md`

Add step:
```markdown
5. Discover and install relevant skills for the chosen stack. Record in `opencode.jsonc`.
```

### `docs/workflows/development-lifecycle.md`

Add to feature flow:
```markdown
Before implementation, check `opencode.jsonc` for relevant skills. Discover and install if missing. When delegating, pass skill list to subagents.
```

## Directory Structure

No new directories. Changes to existing files:

```text
AGENTS.md                          # Add skill discovery + delegation rules
.opencode/agents/orchestrator.md   # Add delegation section + skill check rule
.opencode/agents/architect.md      # Add skill discovery after stack research
opencode.jsonc                     # Add skills.installed section
docs/workflows/new-project-bootstrap.md      # Add skill discovery step
docs/workflows/development-lifecycle.md      # Add skill check to feature flow
```

## Success Criteria

- [ ] `AGENTS.md` includes skill discovery and delegation rules.
- [ ] `.opencode/agents/orchestrator.md` includes `Required Skills:` in delegation context.
- [ ] `.opencode/agents/architect.md` mandates skill discovery after stack research.
- [ ] `opencode.jsonc` contains a `skills.installed` array.
- [ ] `docs/workflows/new-project-bootstrap.md` includes skill discovery step.
- [ ] `docs/workflows/development-lifecycle.md` includes skill check in feature flow.
- [ ] When orchestrator delegates work, subagents receive a `Required Skills:` section.
