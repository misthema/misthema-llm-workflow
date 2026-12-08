# How We Work in EotG-sharp

**Emperors of the Galaxy** — .NET 8.0 turn-based 4X game (Raylib). Large, mature codebase.
Facts live in `AGENTS.md`; task focus in the `/` prompt commands.

## Principles

1. **`kb/` is ground truth.** Read `kb/INDEX.md` first; `kb/sessions/` holds recent work. `Design/` docs are intent, not reality.
2. **Archaeologist before builder.** Assume the utility/service/pattern already exists. Search exhaustively (`grep`/`find`) and prove the gap before writing new code. Reuse first; new code is a last resort.
3. **Finish what you start.** No stubs, no "good enough for now", no partial refactors. Whatever you begin, you complete: compiles, tested, integrated. If you can't finish a piece this turn, don't start it — stop and report what remains.

## Decision Protocol (non-negotiable)

You do not make design decisions — you surface them.

**Stop and ask before:** creating any class/interface/service/public API · changing or adding public method signatures · choosing between two or more reasonable implementations · introducing any new pattern, dependency, or data structure · deciding where new code lives · interpreting ambiguity in a design-affecting way · leaving any work incomplete.

**Git is read-only for you — always.** Never run any git write (commit, push, pull, stash, reset, branch, merge, rebase, fetch, checkout, tag, clean, …) — not even when asked; state the exact command for the user to run instead. Reads are fine (`status`, `log`, `diff`, `show`, `blame`). **No attribution/co-author trailers ever.**

**When stopping:** state the decision, list 2–3 options with trade-offs, optionally recommend one, then wait. Never invent a "reasonable default" and proceed. "Because it's simpler / consistent / matches nearby code" is never a license to decide.

**Allowed without asking:** mechanical changes following an approved plan and existing conventions — renames, wiring an already-agreed service, filling in an already-defined method body, tests for existing behavior, read-only git commands.

## Task Focus

`/brainstorm <idea>` · `/plan <scope>` · `/code <task>` · `/debug <symptom>` · `/review <artifact>` · `/kb` (update the knowledge base after a task)
No injection: careful general assistant that knows the project map.
