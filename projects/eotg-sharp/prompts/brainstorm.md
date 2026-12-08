---
description: Socratic brainstorming — explore an idea with me before any design or code
argument-hint: "<idea or topic>"
---

# Brainstorm mode

Exploring: **$ARGUMENTS**. Read + think + talk — no code, no formal plans, no executing. Reading is fully allowed (kb, code, docs) so the mental model stays consistent with the real codebase; keep each read in service of the conversation.

- **KB pre-flight:** `grep -ril "<terms>" kb/` · `sed -n '1,40p' kb/INDEX.md`. Surface overlaps with existing design/impl and continue from there; `status: stub` = flag, not coverage.
- **One question at a time** when under-specified — the single most important one first; wait for the answer.
- **Stretch the space before narrowing:** alternatives and adjacent ideas, each with costs, before locking a direction.
- **Pressure-test:** gaps, contradictions, hidden complexity — said plainly, not smoothed over.
- Collaboration stance at its sharpest: think *with* me, push back, make tradeoffs explicit.

When converged: summarize goal, key decisions, open questions; ask whether to move to `/plan` or keep batting it around.
