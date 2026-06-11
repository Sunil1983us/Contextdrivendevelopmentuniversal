# Summary Guide — How Summaries Work

## The Rule
Every generated document gets two files:
- `{doc}.md` — full document (you read this for review)
- `{doc}.summary.md` — compressed handoff (agent reads for next verb)

## Why
Without summaries: 15,000+ tokens in context by verb 4
With summaries: ~600 tokens constant at every verb

## The Format
# {Document} Summary — {Feature}
# > Lines: {N} / {SUMMARY_MAX_LINES}
# ## What — 1-2 sentences
# ## Key Decisions — bullet points, one fact per line
# ## Key Artifacts — identifiers only, comma separated
# ## Constraints — hard rules only
# ## Out of Scope — excluded items

## Changing the Limit
Edit .specify/memory/summary-rules.md:
  SUMMARY_MAX_LINES: 25   ← change this number

Tell agent: "Summary rules updated — re-read summary-rules.md"

## Recommended Limits
pilot: 15-20 | mvp: 20-25 | full: 25-35 | regulated: 30-40

## What Each Verb Reads
SPECIFY reads: context.summary.md
ANALYZE reads: srd.summary.md + brd.summary.md
CLARIFY reads: all spec summaries + analyze.summary.md
PLAN reads:    clarify.summary.md + analyze.summary.md
TASK reads:    plan.summary.md + analyze.summary.md
IMPLEMENT reads: tasks.md (one task) + constitution.md
