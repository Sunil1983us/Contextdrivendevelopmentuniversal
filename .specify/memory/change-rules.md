# Change Rules — Dependency Map

CHANGE_IMPACT_ANALYSIS: true
CHANGELOG_REQUIRED: true
REVIEW_GATE_ON_CHANGE: true
TASK_PREFIX_FOR_CHANGES: "CHG"

## Golden Rule
Never update code directly.
Update context.md first (CHANGELOG entry).
Run impact analysis. Propagate through the chain.

## Document Dependency Chain
context.md
  └── brd.md
        └── srd.md
              └── analyze.md
                    └── arch.md
                          ├── hld.md
                          ├── data-model.md
                          ├── api-spec.md
                          ├── resilience.md
                          └── lld.md
                                └── plan.md
                                      └── stories.md
                                            └── tasks.md

## Change → Impact Matrix
Add field to request/response  → api-spec only
Add new endpoint               → srd + api-spec + lld
Add new status                 → srd + api-spec + data-model + hld
Change business rule           → srd + arch (if structural)
Add new DB table               → data-model + arch + lld
Change NFR                     → srd + resilience
Add downstream integration     → srd + arch + api-spec + lld + analyze
Scope upgrade                  → manifest + new documents
Bug fix / refactor             → code only (CHG task, no doc update)

## Impact Analysis Output Format
CHANGE: {description}
VERSION: v{N.N}
DOCUMENTS TO UPDATE: {list with reason}
DOCUMENTS TO SKIP:   {list}
NEW TASKS: CHG-NNN: {description} — est {N} lines — {PR strategy}
TOTAL: {N} documents, {N} tasks, ~{N} lines
