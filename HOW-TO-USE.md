# How To Use — Universal SDD Framework

---

## The 3 Files You Fill Per Project

| File | Time | What You Put In |
|---|---|---|
| `manifest.yml` | 5 min | scope + stack + what to generate |
| `contexts/{f}.md` | 15-30 min | system description |
| `constitution.md` Part 2 | 5 min | domain rules |

Everything else stays the same across all projects.

---

## Manifest Scope Presets

### Pilot
```yaml
generate:
  documents:
    brd: true
    srd: true
    analyze: true
    arch: true
    hld: true
    lld: false
    data_model: true
    api_spec: true
    resilience: false
  delivery:
    stories: true
    plan: true
    tasks: true
    jira: true
    openapi: true
    qa_cases: false
    runbook: false
pr_rules:
  max_lines_per_pr: 400
  max_files_per_pr: 5
  max_class_lines: 200
```

### MVP
```yaml
generate:
  documents:
    brd: true
    srd: true
    analyze: true
    arch: true
    hld: true
    lld: true
    data_model: true
    api_spec: true
    resilience: true
  delivery:
    stories: true
    plan: true
    tasks: true
    adr: true
    jira: true
    openapi: true
    qa_cases: true
    postman: true
    runbook: false
```

### Full
```yaml
generate:
  documents:
    brd: true
    srd: true
    analyze: true
    arch: true
    hld: true
    lld: true
    data_model: true
    api_spec: true
    resilience: true
    investigation: true
    security_design: true
    sla_design: true
  delivery:
    stories: true
    plan: true
    tasks: true
    adr: true
    jira: true
    openapi: true
    qa_cases: true
    postman: true
    runbook: true
```

---

## Stack Presets

### Java Spring Boot
```yaml
stack:
  language: java
  framework: spring-boot
  database: postgresql
  cache: redis
  messaging: rabbitmq
  deployment: docker
```

### TypeScript Express
```yaml
stack:
  language: typescript
  framework: express
  database: postgresql
  cache: redis
  messaging: none
  deployment: docker
```

### Python FastAPI
```yaml
stack:
  language: python
  framework: fastapi
  database: mongodb
  cache: redis
  messaging: kafka
  deployment: kubernetes
```

---

## Summary Limits By Scope

Edit `.specify/memory/summary-rules.md`:
```
pilot:  SUMMARY_MAX_LINES: 20
mvp:    SUMMARY_MAX_LINES: 25
full:   SUMMARY_MAX_LINES: 30
```

---

## Domain Presets for Constitution Part 2

### Payments
```markdown
## P2. Domain Rules
- All monetary amounts: BigDecimal — never double/float
- Currency always accompanies amount
- ISO 20022 message type in every payment method comment
- Idempotency-Key required on all POST endpoints
- All timestamps UTC

## P5. Never Do
❌ Use double/float for monetary amounts
❌ Log IBAN, account numbers, or PII
❌ Hardcode payment scheme values
```

### E-commerce
```markdown
## P2. Domain Rules
- Order total must always be positive
- OrderId immutable once created
- Inventory reservation before payment charge
- Soft delete only — never hard delete orders

## P5. Never Do
❌ Hard-delete any order record
❌ Charge payment before stock confirmed
❌ Expose internal user IDs in API responses
```

### HR
```markdown
## P2. Domain Rules
- GDPR: no PII in logs
- Employee ID unique across all tenants
- Audit trail on all employee data changes
- Role-based access on all endpoints

## P5. Never Do
❌ Log any employee personal data
❌ Cross-tenant data access
❌ Skip audit trail on data changes
```

---

## Reusing for a Second Project

```bash
cp -r sdd-universal/ second-service/
cd second-service
# Change only 3 files:
# 1. .specify/manifest.yml
# 2. .specify/contexts/{new-feature}.md
# 3. .specify/memory/constitution.md Part 2
```

---

## File Ownership Map

| File | Owner | Changes |
|---|---|---|
| `manifest.yml` | You | Per project |
| `contexts/{f}.md` | You | Per feature |
| `constitution.md` Part 2 | You | Per project |
| `summary-rules.md` | You | When limits need changing |
| `change-rules.md` | You | Rarely — dependency map |
| `constitution.md` Part 1 | Framework | Never |
| All templates | Framework | Never |
| `CLAUDE.md` | Framework | Never |
| `copilot-instructions.md` | Framework | Never |
| `PROMPT-GUIDE.md` | Framework | Never |
| `.specify/features/` | Agent | Per run |
| `docs/` | Agent | Per run |
| `src/` | Agent | Per run |
