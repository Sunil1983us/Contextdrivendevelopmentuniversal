---
mode: agent
description: Generate atomic task list from plan
---

# Tasks Prompt

## Before Starting
1. Read `.specify/manifest.yml`
2. Read `.specify/memory/constitution.md`
3. Read `.specify/features/{feature}/plan.summary.md`

## Your Task
Generate the task list using `.specify/templates/tasks-template.md`.

For every task include:
- Estimated line count
- PR strategy (single or split A/B/C)
- Files that will change
- Acceptance criteria

Enforce: no task produces > `manifest.pr_rules.max_lines_per_pr` lines.
Split automatically if estimate exceeds limit.

Save to `.specify/features/{feature}/tasks.md`.
