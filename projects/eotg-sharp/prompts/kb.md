---
description: Update the knowledge base after a task — entries + decision pages
argument-hint: "<optional: what just happened>"
---

# KB update mode

Update `kb/` for what just happened: **$ARGUMENTS** (or infer from conversation). Write step for kb/ only — not new design docs, plans, or code. Rules and schema: `kb/README.md`; full schema: `plans/knowledge-base-system.md`.

1. **Summarize** what happened (one paragraph: discussed / designed / decided / implemented).
2. **Locate affected entries:** `grep -ril "<terms>" kb/`; determine domain; create a new entry only for a genuinely new area.
3. **Update the dev entry** front-matter — advance `status` (`designed → planned → implemented`), refresh pointers (`implemented_in` / `plan` / `design` / `decisions`). Lean prose: the "what/current" only.
4. **Decision made?** → create `kb/decisions/YYYY-MM-DD-<slug>.md` (Context / Decision / Consequences / Related); link from the entry's `decisions:` list.
5. **New entry?** → add it to `kb/<domain>/index.md` and `kb/INDEX.md`.
6. **Wiki pages** (gameplay truth) come from code + the dev's playtest knowledge — never from `Design/` docs; ask the dev for playtest facts.
7. **Session log** → `kb/sessions/YYYY-MM-DD-<slug>.md` (template: `kb/templates/session.md`; rules: `kb/sessions/00-index.md`). One per finished session, written once, immutable — the narrative lives there so entries never absorb it.

**Anti-rot (non-negotiable):** entry prose = what/current; the *why* is linked (decision page), never duplicated. Never paste session narrative into an entry.

**Finish:** report entries touched, decisions added, status transitions, new stubs, session log path.
