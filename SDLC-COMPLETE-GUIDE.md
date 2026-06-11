# Complete SDLC Guide
# Spec-Driven Development — 6-Verb Full Lifecycle
# SPECIFY → ANALYZE → CLARIFY → PLAN → TASK → IMPLEMENT

---

## 1. The 6-Verb Model — Why This Order

```
SPECIFY    Extract what the system must do from context
           ↓
ANALYZE    Understand risks, dependencies, complexity
           BEFORE making any design decisions
           ↓
CLARIFY    Resolve ambiguities BEFORE designing
           Analysis makes clarification targeted
           ↓
PLAN       Design the architecture informed by risk analysis
           ↓
TASK       Break into Feature → Story → Task
           Generate Jira before implementation starts
           ↓
IMPLEMENT  Build one task at a time
           PR rules enforced throughout
```

### Why Each Verb Exists

**SPECIFY** — without a written spec, the agent invents.
Every line of code must trace back to a requirement.

**ANALYZE** — without risk analysis, design is blind.
Knowing the hard parts before designing avoids wrong architecture.

**CLARIFY** — without answering ambiguities, design is guesswork.
The most expensive bugs come from misunderstood requirements.

**PLAN** — without a plan, tasks are random.
Architecture decisions shape all downstream implementation.

**TASK** — without Feature→Story→Task, the team has no sprint plan.
Jira before implementation = team alignment before first line of code.

**IMPLEMENT** — without PR rules, code is unreviable.
One task = one PR = one reviewable unit of work.

---

## 2. The Hard Gates

```
After SPECIFY:
  → Human reviews spec documents
  → ANALYZE can start

After ANALYZE:
  → Human reviews risk register
  → High risks acknowledged
  → CLARIFY can start

After CLARIFY (all items resolved):
  → clarify.summary.md written
  → PLAN can start

After PLAN:
  → Human reviews ARCH + HLD + LLD
  → TASK can start

After TASK (stories + tasks approved):
  → stories.md reviewed — stories make business sense?
  → tasks.md reviewed — tasks in right order, correctly sized?
  → Jira imported — team aligned
  → IMPLEMENT can start

During IMPLEMENT:
  → Each task: estimate before code
  → Each PR: within size limits
  → Each task: human reviews PR before next task starts
```

---

## 3. The 3 Files You Own

### File 1: manifest.yml (5 min)
```yaml
project:
  name: "Your Service"
  scope: "pilot"          # pilot | mvp | full
  feature: "feature-name"
  context_file: "feature-name.md"
stack:
  language: "java"
  framework: "spring-boot"
  database: "postgresql"  # or none
  messaging: "none"       # or rabbitmq | kafka
generate:
  documents:
    brd: true
    srd: true
    analyze: true         # always true — risks always matter
    arch: true
    hld: true
    lld: false            # mvp+
    data_model: true      # false if no database
    api_spec: true
    resilience: false     # mvp+
  delivery:
    stories: true         # Feature→Story→Task always
    plan: true
    tasks: true
    jira: true            # generated at TASK verb
    openapi: true
    qa_cases: false       # mvp+
    runbook: false        # mvp+
pr_rules:
  max_lines_per_pr: 400
  max_files_per_pr: 5
  max_class_lines: 200
```

### File 2: contexts/{feature}.md (15-30 min)
Use context-template.md. Must include CHANGELOG section.
Answer: What, Actors, Flows, Integrations, Rules, Constraints, Out of Scope.

### File 3: constitution.md Part 2 (5 min)
Domain rules, data rules, API rules, project-specific guardrails.

---

## 4. How Summaries Work

Every document generates a companion `.summary.md`:
- Full doc = you read for review
- Summary = agent reads for next verb (not the full doc)

```
Token budget per verb (with summaries):  ~600 tokens
Token budget per verb (without):         15,000+ tokens
```

Change limit in `.specify/memory/summary-rules.md`:
```
SUMMARY_MAX_LINES: 25   ← change this
```

---

## 5. Feature → Story → Task

At the TASK verb the agent produces three levels:

```
FEATURE: {Business Capability}
  └── STORY-001: As {actor} I want {X} so that {Y}
  │     Acceptance criteria: linked to FRs
  │     Story points: 1/2/3/5/8
  │     Sprint: 1
  │     TASK-001: {technical unit} — 80 lines — single PR
  │     TASK-002: {technical unit} — 120 lines — single PR
  │
  └── STORY-002: As {actor} I want {X} so that {Y}
        TASK-003: {technical unit} — 350 lines — SPLIT A/B
        TASK-004: {technical unit} — 90 lines — single PR
```

Jira CSV generated at TASK verb — import before implementation starts.
Team creates sprint board and aligns before first line of code.

---

## 6. PR Rules

Every task before coding:
```
Estimate lines
  If > 400: SPLIT into A/B/C sub-tasks
  If within: proceed

After each task:
  State: {N} files, {N} lines
  Confirm: all acceptance criteria ✅
  State: PR ready
  Wait for go
```

Change in manifest.yml:
```yaml
pr_rules:
  max_lines_per_pr: 300   ← stricter if needed
```

---

## 7. Change Management

The golden rule: **Context first, always.**

```
Change arrives
  ↓
Update context.md + CHANGELOG
  ↓
Run impact analysis (change-rules.md)
  ↓
Review impact list (you approve)
  ↓
Update ONLY affected documents
  ↓
Append CHG-NNN tasks to tasks.md
  ↓
Implement CHG tasks (same PR rules)
```

Apply the 6 verbs to changes — re-run only affected verbs:
```
Small change (new field):   re-run SPECIFY (api-spec only) + TASK
Medium change (new flow):   re-run SPECIFY + ANALYZE + CLARIFY + TASK
Large change (new scope):   re-run all 6 verbs
```

---

## 8. Scope Progression

```
pilot → mvp → full

Each upgrade:
  1. Edit manifest.yml (flip flags to true)
  2. Increase SUMMARY_MAX_LINES if needed
  3. Tell agent: "Scope upgraded — generate newly enabled docs only"
  4. Re-run affected verbs (SPECIFY for new docs, TASK for new stories)
```

| Scope | Documents | Delivery | Summary Lines |
|---|---|---|---|
| Pilot | brd, srd, analyze, arch, hld, data_model, api_spec | stories, tasks, jira, openapi | 20 |
| MVP | + lld, resilience, adr | + qa_cases, postman | 25 |
| Full | + investigation, security_design, sla_design | + runbook | 30-35 |

---

## 9. Agent Reference

### Claude Code Desktop
```
Reads: CLAUDE.md (auto on startup)
Best for: full pipeline, test execution, auto-fix
Start: cd your-project && claude
```

### GitHub Copilot
```
Reads: .github/copilot-instructions.md (auto)
Slash commands: /specify /analyze /clarify /plan /task /implement
Best for: document generation + incremental tasks
Start: Open VS Code at project root
```

### Switching Between Agents
Same files, same output location.
Claude Code for complex generation, Copilot for incremental work.
No migration — both read from `.specify/`.

---

## 10. Full SDLC Checklist

### Setup
- [ ] Framework copied to project
- [ ] manifest.yml filled — scope + stack + flags
- [ ] context.md written — all sections including CHANGELOG
- [ ] constitution.md Part 2 filled
- [ ] summary-rules.md limit set
- [ ] Git initialised + first commit

### SPECIFY
- [ ] All enabled documents generated
- [ ] Each has companion .summary.md
- [ ] BRD reviewed — business objectives correct?
- [ ] SRD reviewed — all FRs and NFRs complete?
- [ ] API Spec reviewed — contracts match context?
- [ ] Data Model reviewed — schema correct?

### ANALYZE
- [ ] Risk register complete — all risks with mitigation
- [ ] Dependencies mapped — all external teams identified
- [ ] Complexity hotspots flagged
- [ ] NFR constraints documented
- [ ] Unknowns listed — spikes identified
- [ ] Recommendation reviewed and agreed

### CLARIFY
- [ ] All AMB items answered
- [ ] All GAP items answered
- [ ] All CON items resolved
- [ ] All ASM items confirmed or corrected
- [ ] All OQ items decided
- [ ] All HR items from analyze.md addressed
- [ ] clarify.summary.md written and verified

### PLAN
- [ ] Architecture reviewed — right patterns chosen?
- [ ] HLD diagrams correct?
- [ ] LLD class design sensible? (if enabled)
- [ ] ADRs capture key decisions? (if enabled)
- [ ] Plan approved before TASK

### TASK
- [ ] Feature definition correct?
- [ ] All stories have clear acceptance criteria?
- [ ] Story points reasonable?
- [ ] Sprint plan sensible?
- [ ] All tasks mapped to a story
- [ ] All tasks have estimated lines
- [ ] All over-limit tasks marked SPLIT
- [ ] Jira CSV ready for import
- [ ] stories.md AND tasks.md both approved

### IMPLEMENT
- [ ] Each task estimated before coding
- [ ] Each PR under max_lines + max_files
- [ ] Paired test in every PR
- [ ] All acceptance criteria confirmed before next task
- [ ] All tests passing before merge
- [ ] Delivery artifacts generated (if enabled)

### Change Management
- [ ] context.md updated FIRST with CHANGELOG entry
- [ ] Impact analysis run before touching documents
- [ ] Only affected documents updated
- [ ] CHG tasks appended to tasks.md
- [ ] PR rules applied to CHG tasks

