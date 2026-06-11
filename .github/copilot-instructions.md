# Copilot Instructions — Universal SDD Framework
# 6-Verb Model: SPECIFY → ANALYZE → CLARIFY → PLAN → TASK → IMPLEMENT

> Copilot reads this file automatically.
> Always open VS Code at project root — not parent folder.

---

## Before Every Response
1. Read `.specify/manifest.yml`
2. Read `.specify/memory/constitution.md`
3. Read `.specify/memory/summary-rules.md`
4. Only generate what manifest flags are `true`
5. Follow PR size rules from manifest `pr_rules`

---

## The 6 Slash Commands

| Command | Verb | What It Does |
|---|---|---|
| `/specify` | SPECIFY | Generate spec docs from context |
| `/analyze` | ANALYZE | Risk + dependency + complexity analysis |
| `/clarify` | CLARIFY | Surface ambiguities — human answers required |
| `/plan` | PLAN | Architecture + HLD + LLD |
| `/task` | TASK | Feature → Story → Task + Jira CSV |
| `/implement` | IMPLEMENT | Execute one task at a time |

---

## Hard Gates
- `/analyze` must complete before `/clarify`
- `/clarify` answers must be filled before `/plan`
- `/plan` must be approved before `/task`
- `/task` (stories.md) must be approved before `/implement`

---

## Summary Rules
After every document: read summary-rules.md, write .summary.md.
Never exceed SUMMARY_MAX_LINES.

---

## PR Rules
Before any implementation: estimate lines.
If > max_lines_per_pr → split → show plan → wait for confirmation.

---

## Story Structure
At `/task`: produce Feature → Story → Task hierarchy.
Generate Jira CSV at TASK verb — not at delivery.
