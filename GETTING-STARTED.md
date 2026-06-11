# Getting Started — Universal SDD Framework
# 5 Steps, Any Project, Any Stack

---

## What This Is

A reusable framework for building any application
using 6-verb spec-driven development.

You provide: what the system does (context file)
Framework + Agent: generates everything else

---

## Prerequisites

```bash
# Claude Code Desktop (recommended)
npm install -g @anthropic-ai/claude-code

# OR GitHub Copilot in VS Code
# Install GitHub Copilot + GitHub Copilot Chat extensions
```

---

## Step 1 — Copy Framework (2 min)

```bash
cp -r sdd-universal/ my-new-service/
cd my-new-service
git init
git add .
git commit -m "chore: SDD framework scaffold"
```

---

## Step 2 — Fill manifest.yml (5 min)

Edit `.specify/manifest.yml`:
- Set your project name, scope, feature name
- Set your stack (language, framework, database)
- Set which documents to generate (true/false)

Quick scope presets are in HOW-TO-USE.md.

---

## Step 3 — Write Your Context (15-30 min)

Create `.specify/contexts/{feature-name}.md`
Use `.specify/templates/context-template.md` as your starting point.

Must answer:
```
What does this service do?
Who calls it?
What are the key flows (step by step)?
What integrations are involved?
What are the constraints?
What is out of scope?
```

---

## Step 4 — Fill Constitution Part 2 (5 min)

Edit `.specify/memory/constitution.md` — Part 2 only.
Add your domain rules, data rules, guardrails.
Leave Part 1 (universal rules) exactly as is.

---

## Step 5 — Run the Pipeline

### Claude Code Desktop
```bash
cd my-new-service
claude
```
Paste Step 0 from PROMPT-GUIDE.md → follow the 6 verbs.

### GitHub Copilot
Open VS Code at the project root.
Open Copilot Chat → paste Step 0 from PROMPT-GUIDE.md.

---

## The 6 Verbs in Order

```
1. SPECIFY    → generate spec documents
2. ANALYZE    → risk + complexity analysis
3. CLARIFY    → resolve ambiguities (you answer)
4. PLAN       → architecture + design
5. TASK       → Feature → Story → Task + Jira
6. IMPLEMENT  → code one task at a time
```

See PROMPT-GUIDE.md for the exact prompt for each verb.

---

## Read Next

| File | Read When |
|---|---|
| PROMPT-GUIDE.md | Running the pipeline — all prompts |
| SDLC-COMPLETE-GUIDE.md | Full lifecycle reference |
| HOW-TO-USE.md | Scope presets + stack presets |
| CHANGE-GUIDE.md | Making changes to existing work |
| docs/SUMMARY-GUIDE.md | How summaries work + changing limits |
