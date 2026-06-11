# Summary Rules

SUMMARY_MAX_LINES: 25
SUMMARY_MAX_TOKENS: 400

# Recommended by scope:
# pilot:  15-20 lines
# mvp:    20-25 lines
# full:   25-35 lines
# regulated domain: up to 40 lines

## Format (always use this structure)
# {Document} Summary — {Feature}
# > Lines: {N} / {SUMMARY_MAX_LINES}
# ## What
# {1-2 sentences}
# ## Key Decisions
# - {one fact per line}
# ## Key Artifacts
# {identifiers only — comma separated}
# ## Constraints
# - {hard rule}
# ## Out of Scope
# - {excluded item}

## Trimming priority (if over limit):
# 1. Remove Out of Scope first
# 2. Trim Key Artifacts to IDs only
# 3. Trim Constraints to 2 hardest rules
# 4. Trim Key Decisions to most impactful
# 5. Never remove What section

## To change limit:
# Edit SUMMARY_MAX_LINES above
# Tell agent: "Summary rules updated — re-read summary-rules.md"
