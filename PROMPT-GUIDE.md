# Universal SDD Prompt Guide
# 6-Verb Model: SPECIFY → ANALYZE → CLARIFY → PLAN → TASK → IMPLEMENT
# Claude Code Desktop + GitHub Copilot

---

## Overview

```
SPECIFY    → What must the system do?
ANALYZE    → What are the risks and complexity?
CLARIFY    → What is ambiguous or missing?
PLAN       → How will we build it?
TASK       → Feature → Story → Task + Jira
IMPLEMENT  → Build one task at a time
```

Same prompts every project. Manifest controls the output.

---

## STEP 0 — Startup (Every Session)

### Claude Code
```
Read CLAUDE.md
Read .specify/manifest.yml
Read .specify/memory/constitution.md
Read .specify/memory/summary-rules.md
Read .specify/memory/change-rules.md

Confirm:
  PROJECT:  name, scope, feature, context file
  WILL GENERATE: [list true documents]
  WILL SKIP:     [list false documents]
  STACK:    language + framework
  PR RULES: max lines, max files, max class lines
  SUMMARY:  SUMMARY_MAX_LINES

State which verb you are ready to execute.
```

### Copilot
```
@workspace Read .github/copilot-instructions.md
.specify/manifest.yml .specify/memory/constitution.md
Confirm scope + will/skip + PR rules.
```

---

## VERB 1 — SPECIFY

### Claude Code
```
Read .specify/manifest.yml
Read .specify/contexts/{manifest.project.context_file}
Read .specify/memory/constitution.md + summary-rules.md

Execute SPECIFY:
Generate all documents where
manifest.generate.documents.{name} = true.
Skip all where false — no questions.

For each document:
  1. Read .specify/templates/{doc}-template.md
  2. Derive strictly from context — never invent
  3. Mark assumptions: [ASSUMPTION: ...]
  4. Save {doc}.md + {doc}.summary.md

Order: brd → srd → api-spec → data-model → arch → hld

List generated + skipped. State: ready for ANALYZE.
```

### Copilot
```
@workspace /specify
#file:.specify/contexts/{feature}.md
```

---

## VERB 2 — ANALYZE

### Claude Code
```
Read .specify/memory/constitution.md + summary-rules.md
Read .specify/features/{feature}/srd.summary.md
Read .specify/features/{feature}/brd.summary.md
Read .specify/templates/analyze-template.md

Execute ANALYZE:
Produce a full analysis covering:
  - RISKS: what could go wrong (likelihood + impact + mitigation)
  - DEPENDENCIES: internal + external + timeline
  - COMPLEXITY: by feature area + by FR
  - NFR IMPACT: design constraints from NFRs
  - ASSUMPTIONS: what we are assuming + impact if wrong
  - UNKNOWNS: items needing spike work
  - RECOMMENDATION: approach + items to raise in CLARIFY

Rules:
  - Be thorough — surface all risks now, not during implementation
  - Flag high-risk FRs explicitly — they need special CLARIFY attention
  - Complexity hotspots will be used in TASK for PR sizing

Save to: .specify/features/{feature}/analyze.md + analyze.summary.md
Present findings. Wait for review before CLARIFY.
```

### Copilot
```
@workspace /analyze
```

---

## VERB 3 — CLARIFY

### Claude Code — Generate Questions
```
Read .specify/memory/constitution.md + summary-rules.md
Read all .specify/features/{feature}/*.md spec documents
Read .specify/features/{feature}/analyze.md
Read .specify/templates/clarify-template.md

Execute CLARIFY:
Review spec + analysis. Find and document:
  AMB-NNN: ambiguities (two valid interpretations)
  GAP-NNN: missing information needed for design
  CON-NNN: contradicting requirements
  ASM-NNN: assumptions needing confirmation
  OQ-NNN:  open questions needing human decision
  HR-NNN:  high-risk items from analyze.md needing clarification

Rules:
  - Every item: unique ID + where found + why it matters
  - High-risk items from analyze.md get HR-NNN entries
  - Do NOT design — questions only
  - Over-clarify is better than under-clarify

Save to: .specify/features/{feature}/clarify.md
Present the report. WAIT for your answers.
Do NOT proceed to PLAN until all items answered.
```

### YOU — Fill the Answers
```
Open .specify/features/{feature}/clarify.md
Fill every answer field.
Update STATUS TABLE to RESOLVED/CONFIRMED/DECIDED.
Save the file.
Tell agent: "clarify.md answered — update spec and write summary"
```

### Claude Code — After Answers
```
Read .specify/features/{feature}/clarify.md (with answers)
Read .specify/memory/summary-rules.md

1. Update affected spec documents with clarified answers
   Mark each change: <!-- Clarified: {ID} -->
   Regenerate .summary.md for each updated doc

2. Write clarify.summary.md:
   List all resolved items: ID + one-line resolution
   Confirm: all items RESOLVED/CONFIRMED/DECIDED

State: "CLARIFY complete — ready for PLAN"
```

### Copilot
```
@workspace /clarify
```
Fill answers in clarify.md then:
```
@workspace Read clarify.md with answers.
Update spec. Write clarify.summary.md.
```

---

## VERB 4 — PLAN

### Claude Code
```
Read .specify/manifest.yml
Read .specify/memory/constitution.md + summary-rules.md
Read .specify/features/{feature}/clarify.summary.md
Read .specify/features/{feature}/analyze.summary.md
Read all spec .summary.md files

Confirm clarify.summary.md exists — stop if missing.

Execute PLAN (skip where manifest = false):

1. Architecture
   Read arch-template.md
   Shape decisions around risks from analyze.md
   → arch.md + arch.summary.md

2. HLD (if manifest.hld = true)
   Read hld-template.md
   All diagrams in Mermaid
   → docs/hld/hld.md + hld.summary.md

3. LLD (if manifest.lld = true)
   Read lld-template.md
   Class diagram + sequence diagrams in Mermaid
   → docs/lld/lld.md + lld.summary.md

4. ADRs (if manifest.adr = true)
   Read adr-template.md
   One ADR per key decision (informed by analyze.md)
   → docs/architecture/adr/ADR-{NNN}-{title}.md

Save plan.md + plan.summary.md
List all generated. State: ready for TASK after review.
```

### Copilot
```
@workspace /plan
```

---

## VERB 5 — TASK

### Claude Code
```
Read .specify/manifest.yml
Read .specify/memory/constitution.md + summary-rules.md
Read .specify/features/{feature}/plan.summary.md
Read .specify/features/{feature}/analyze.summary.md
Read .specify/features/{feature}/clarify.summary.md

Execute TASK:

1. Feature and Story Breakdown
   Read feature-story-template.md
   Structure: FEATURE → STORY → TASK
   Each story: As {actor} I want {capability} so that {value}
   Each story: Acceptance criteria linked to FRs
   Each story: Story points (1/2/3/5/8)
   Each story: Sprint assignment
   High-complexity areas from analyze.md → larger story point estimates
   → .specify/features/{feature}/stories.md + stories.summary.md

2. Task List
   Read tasks-template.md
   Each task mapped to a story (STORY-NNN)
   Each task: estimated lines, PR strategy, acceptance criteria
   High-risk areas from analyze.md → pre-flag for SPLIT
   Auto-split any task > manifest.pr_rules.max_lines_per_pr
   → .specify/features/{feature}/tasks.md

3. Jira Export (if manifest.delivery.jira = true)
   Read jira-export-template.md
   Hierarchy: Epic → Story → Task
   Include: story points, sprint, acceptance criteria
   → docs/jira/stories.md
   → docs/jira/jira-import.csv

List all stories + tasks + PR strategy.
State: "TASK complete — review stories.md + tasks.md before IMPLEMENT"
Wait for approval of both files.
```

### Copilot
```
@workspace /task
```

---

## VERB 6 — IMPLEMENT

### Claude Code (per task)
```
Read .specify/manifest.yml
Read .specify/memory/constitution.md
Read .specify/features/{feature}/tasks.md

Execute IMPLEMENT — TASK-{NNN}: {title}

Before writing:
  1. State estimated lines
  2. If > max_lines_per_pr:
     Show SPLIT plan (A, B, C...) → wait for confirmation
  3. If within limit:
     State "Estimated {N} lines — proceeding"

While writing:
  - Use manifest.stack.language + framework patterns
  - Follow constitution Part 1 + Part 2
  - Write paired test alongside — never after
  - No class > max_class_lines lines

After writing:
  - List: files changed + total lines
  - Confirm each criterion: ✅ {criterion}
  - State: "PR ready — {N} lines, {N} files"
  - Wait for go before next task
```

### Copilot
```
@workspace /implement TASK-{NNN}
```

---

## DELIVERY — After All Tasks

### Claude Code
```
Read .specify/manifest.yml
Read all summary files

Generate all where manifest.generate.delivery.{name} = true:
  qa_cases = true  → docs/qa/functional-test-cases.md
  postman = true   → docs/qa/postman-collection.json
  openapi = true   → docs/openapi.yaml
  runbook = true   → docs/runbook/local-setup.md
                     docs/runbook/docker-compose-guide.md

Skip false — no questions. List generated + skipped.
```

---

## CHANGE MANAGEMENT

```
SPECIFY:   Update context.md + CHANGELOG
           Re-run SPECIFY for affected docs only
           (Use change-rules.md impact matrix)

ANALYZE:   Re-run ANALYZE if risk profile changed
           (new integration, new NFR, scope change)

CLARIFY:   Re-run CLARIFY for new ambiguities only

PLAN:      Update arch/lld if structural change

TASK:      Append CHG-NNN tasks to tasks.md
           Update affected stories in stories.md

IMPLEMENT: Execute CHG tasks one at a time
           Same PR rules apply
```

---

## SCOPE UPGRADE

```
1. Edit manifest.yml — flip new flags to true
2. Edit summary-rules.md — increase SUMMARY_MAX_LINES if needed
3. Tell agent:

"Manifest upgraded to {mvp/full}.
 Re-read manifest.yml.
 Execute SPECIFY for newly enabled docs only: {list}
 Execute ANALYZE (refresh with new scope)
 Re-run CLARIFY if new risks surface
 Execute PLAN for newly enabled docs: {list}
 Execute TASK to update stories + tasks"
```

---

## RECOVERY PROMPTS

### Lost context
```
Re-read CLAUDE.md + manifest.yml + constitution.md + summary-rules.md
Project: {name} | Feature: {feature} | Current: {verb} / TASK-{NNN}
Continue from here.
```

### Regenerate document
```
Discard .specify/features/{feature}/{doc}.md
Re-read .specify/templates/{doc}-template.md
Regenerate from context. Save same path + summary.
```

### Fix failing test
```
Failing test: {paste error}
Read failing class. Fix → re-run → confirm green.
Do not move to next task until passing.
```

### PR too large
```
TASK-{NNN} = {N} lines — exceeds limit.
Split before committing. Show plan. Wait for go.
```

### Change summary limit
```
summary-rules.md SUMMARY_MAX_LINES = {N}
Re-read .specify/memory/summary-rules.md.
Apply to all future summaries.
```

---

## Quick Reference

| Verb | Claude Code | Copilot | Output | Gate |
|---|---|---|---|---|
| SPECIFY | Paste prompt | `/specify` | spec docs + summaries | None |
| ANALYZE | Paste prompt | `/analyze` | analyze.md + summary | Review |
| CLARIFY | Paste prompt | `/clarify` | clarify.md → you answer | All resolved |
| PLAN | Paste prompt | `/plan` | arch + hld + lld | Approved |
| TASK | Paste prompt | `/task` | stories + tasks + Jira | Approved |
| IMPLEMENT | Per-task prompt | `/implement TASK-NNN` | code + tests | Per task |
| DELIVERY | Paste prompt | `/jira` `/qa` | artifacts | After impl |

