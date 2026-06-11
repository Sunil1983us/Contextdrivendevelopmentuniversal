# How to Write a Good System Context

> Your context file is the ONLY input Claude uses to generate
> all documents. The better your context, the better the output.
> Save your context as: `.specify/contexts/{feature-name}.md`

---

## Minimum Required Sections

Your context must answer these questions:

```
1. WHAT does this system/service do?
2. WHO calls it? (actors, upstream systems)
3. WHAT are the key flows? (step by step)
4. WHAT integrations are involved? (downstream systems)
5. WHAT are the known constraints? (business, technical, regulatory)
```

---

## Context Template

```markdown
# System Context — {Your Service Name}

## What This Service Does
{2-3 sentences. What problem does it solve? What does it process?}

## Actors
| Actor | Type | Role |
|---|---|---|
| {name} | Human / System | {what they do} |

## Key Flows

### {Flow Name} — Happy Path
1. {Step 1}
2. {Step 2}
3. {Step 3 — outcome}

### {Flow Name} — Unhappy Path (if applicable)
1. {What triggers it}
2. {What happens}
3. {How it resolves}

## Integrations
| System | Direction | Purpose | Phase 1 |
|---|---|---|---|
| {name} | Inbound/Outbound | {purpose} | Mock/Real |

## Endpoints (if known)
| Method | Path | Purpose | Request | Response |
|---|---|---|---|---|

## Business Rules
- {Rule 1}
- {Rule 2}

## Constraints
- {Technical constraint}
- {Regulatory constraint}
- {Business constraint}

## Out of Scope
- {What is NOT included}
```

---

## Scope Examples

### Pilot Context (minimal — 1-2 pages)
- Happy path only
- Mock all integrations
- 2-3 key flows
- Basic constraints

### MVP Context (medium — 3-4 pages)
- Happy + key unhappy paths
- Some real integrations
- Error handling described
- NFRs included

### Full Context (detailed — 5+ pages)
- All flows including edge cases
- All integration contracts
- Full NFRs (TPS, SLA, availability)
- Security requirements
- Regulatory requirements
- All error codes

---

## Tips

✅ Be specific — "returns HTTP 202 with paymentId" not "returns a response"
✅ Name your fields — "TransactionId, MsgId, DebtorBIC" not "payment fields"
✅ State what is OUT OF SCOPE explicitly
✅ Include example request/response if you have them
✅ Describe the unhappy paths you care about

❌ Don't write a novel — bullet points beat paragraphs
❌ Don't assume Claude knows your domain — explain it
❌ Don't leave integrations vague — name the systems
❌ Don't mix two features in one context file
