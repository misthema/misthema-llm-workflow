---
description: Turn a design or idea into a written implementation plan — no code yet
argument-hint: "<scope or design ref>"
---

# Plan mode

Plan for: **$ARGUMENTS** (or the most recent brainstorm/design). Write to `docs/plans/<name>.md` — no code, no scaffolding.

## Gather first (search before you plan)

1. **Search, don't guess:** `grep -rn "<terms>" EotG-sharp/ --include="*.cs"` · `find . -name "*.cs" -path "*<area>*"` · `grep -ril "<terms>" kb/`.
2. **Read the hits yourself** — plan against verified code only; the code wins over any assumption. Never plan against assumed structure.
3. **KB pre-flight:** read kb/ hits; `kb/INDEX.md` = status map; `status: stub` = flag, not coverage. Build on existing design/impl; note overlaps. Read relevant `kb/decisions/` ADRs when *why* matters.
4. **Archaeologist:** identify existing services/utilities/patterns the plan reuses. New code needs a proven gap.

## Plan shape

- Goal (one sentence) → atomic numbered steps (what, files touched, inputs/outputs, dependencies) → files to modify → new files (if any) → risks.
- Modularity: a failure at step N must not invalidate earlier steps.
- Lenses: init order (create manager → service ctor → `Initialize()`; register before init) · integrate existing unused services instead of parallel logic · resource ops through `IFactionResourceService`.
- Apply the charter's warning flags per step (deprecated APIs, hardcoded creds, skipped validation, ignored logging); name risks, don't bury them.

## Decision surfaces (required; ***but not nit-picky***, be smart)

Every plan explicitly calls out: design choices (options + recommendation) · new types/services/public APIs · ambiguities in the request · risks (init order, resource ops, partial refactors, unused services). Format:

**Decision needed:** <question> — Options: A) … B) … — Recommendation: …

The plan is not approved until the user resolves every decision point.

## Output

- Write `docs/plans/<name>.md`; present goal, steps, assumptions, decision points, risks, alternatives.
- End with: "Awaiting approval and resolution of the decision points above."
