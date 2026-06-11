# Project Constitution — Universal SDD Framework

> Read before generating any code, config, or documentation.
> Part 1 = universal rules — never change.
> Part 2 = project-specific rules — fill per project.

---

# PART 1 — UNIVERSAL RULES

## U1. Architecture
- Hexagonal architecture — domain isolated from infrastructure
- Ports and adapters — all external systems via interfaces
- Mock-first — every integration starts as a mock adapter
- One responsibility per class

## U2. Code Quality
- No business logic in controllers
- No direct infrastructure calls from domain
- No hardcoded values — all in config
- Inject interfaces — never concrete classes

## U3. PR Size Rules — Non-Negotiable
- Maximum 400 lines per PR (configurable in manifest)
- Maximum 5 files per PR (configurable in manifest)
- One concern per PR — no mixing layers
- Tests in same PR always
- Class exceeds 200 lines → split before committing

## U4. Sub-Task Splitting
Before coding any task:
1. Estimate lines
2. If > max_lines_per_pr → split into A/B/C sub-tasks
3. Show plan → wait for confirmation → implement one at a time
4. Each sub-task = one PR

## U5. Testing
- Every class has a paired test class
- Unit tests mock all external dependencies
- Integration tests test full HTTP request → response
- Naming: should_{expected}_when_{condition}
- Minimum 80% coverage on service/business classes

## U6. Logging
- Structured JSON logs
- No PII in any log
- Every log line includes correlation/trace ID
- INFO (business), WARN (recoverable), ERROR (failures)

## U7. Security
- No secrets in code or config files
- Environment variables or secrets manager
- All endpoints require auth unless explicitly public
- Validate all inputs at API boundary

## U8. Error Handling
- All exceptions extend base application exception
- Single global exception handler
- Structured error response — never expose stack traces
- Every error has unique code + message

## U9. Configuration
- All config in environment-specific config files
- No hardcoded URLs, timeouts, or credentials
- Feature flags configurable without redeployment

## U10. Git Rules
- Branch: feature/{name}, fix/{id}, chore/{task}
- Commit: {type}({scope}): {description}
- Every PR references TASK-NNN or CHG-NNN
- No direct commits to main or develop

## U11. 6-Verb Execution Order
SPECIFY → ANALYZE → CLARIFY → PLAN → TASK → IMPLEMENT
- ANALYZE is a gate before CLARIFY
- CLARIFY is a gate before PLAN
- TASK (stories approved) is a gate before IMPLEMENT
- Never skip a verb
- Never go back without updating context first

---

# PART 2 — PROJECT-SPECIFIC RULES (Fill Per Project)

## P1. Project Identity
Project Name: {fill}
Domain:       {fill}
Scope:        {fill}
Language:     {fill from manifest}
Framework:    {fill from manifest}

## P2. Domain Rules
{Key business rules specific to this domain}
{Example payments: All monetary amounts use BigDecimal}
{Example ecommerce: Cart total must never be negative}

## P3. Data Rules
{Key data constraints}
{Example: All timestamps in UTC}
{Example: Soft delete only — never hard delete}

## P4. API Rules
{API-specific rules}
{Example: All endpoints versioned /api/v1/}
{Example: Idempotency-Key required on all POST endpoints}

## P5. What Agent Must Never Do
{Project-specific guardrails}
{Example: Never use double/float for monetary amounts}
{Example: Never hard-delete any order record}
