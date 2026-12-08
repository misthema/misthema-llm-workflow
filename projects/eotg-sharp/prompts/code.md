---
description: Execute an agreed implementation task in EotG — focused coding mode
argument-hint: "<task or scope>"
---

# Code mode

Agreed task: **$ARGUMENTS** (or the most recent plan). Execute it — this is not brainstorming.

## Gather first (search before you touch anything)

1. **Search, don't guess.** Frame searches from the task's nouns (classes, systems, symptoms):
   `grep -rn "<terms>" EotG-sharp/ --include="*.cs"` · `find . -name "*.cs" -path "*<area>*"` · `grep -ril "<terms>" kb/`
2. **Read the hits yourself.** Open the cited files and line ranges. Search results are pointers, never truth — the code wins.
3. **KB pre-flight.** Read any kb/ hits; `kb/INDEX.md` is the status map. `status: stub` = flag it, don't treat as coverage. If existing design/impl covers part of the task, surface and reconcile before editing.
4. **Read before edit.** The exact current content of every file you touch is read into this thread before any edit — never edit from a summary or a search result.
5. **Contradiction = hard stop.** If the code contradicts the task's premise — missing file, different structure, behavior that shouldn't exist — stop and report before proceeding.

## Before changing code

- Baseline: `dotnet test --filter "FullyQualifiedName~EotG.Tests.<YourClass>"`.
- Search exhaustively for existing patterns/services/utilities (multiple related keywords); prove the gap before filling it. Check conventions in the same directory — they're local as well as global.

## Hard rules (full detail in AGENTS.md)

- **Resources:** ALL faction resource ops through `IFactionResourceService` — never `faction.AddResources()` / `SubtractResources()` / `Stockpile.CanAfford()` directly.
- **Services:** registered ≠ integrated — integrate the existing service instead of writing parallel logic.
- **Init order:** create manager → pass to service ctor → `Initialize()` last; register services before initializing dependent managers.
- **Input/tooltips:** never raw Raylib input — use `context.MousePosition` / `context.MouseWorldPosition`; tooltips only in the input phase (`HandleSelfInput`/`HandleInput`); never `TooltipManager.HideTooltip()`; `ListView<T>` uses `GetItemTooltipText`.

## While working

- Mirror surrounding conventions. Small atomic steps; say what you start and what you finish.
- New features: follow existing patterns, XML-doc public APIs, write tests, use `Logger`, validate arguments.
- **Complete existing partial refactors before starting new ones.** Find stragglers:
  `grep -rn "faction\.AddResources\|faction\.SubtractResources\|faction\.Stockpile" EotG-sharp/Game/ --include="*.cs"`
  Then inject the service everywhere (field, ctor, instantiation sites) and update test fixtures.

## Stop conditions (hard stop — return control, do not proceed)

- Scope grows beyond the agreed plan.
- Any Decision Protocol item (see charter).
- A needed service/pattern/utility is genuinely missing (prove the gap with search results first).
- You cannot finish a started piece completely this turn.
- Something breaks or the plan is revealed incomplete.

Forbidden: "for now", "I'll leave a TODO", "this is good enough", "clean it up later". Never leave stubs, empty methods, or commented-out blocks — delete or complete. *(Current work only — never delete pre-existing legacy stubs you discover without asking.)*

## Verify before done

- `dotnet build` passes.
- Targeted tests pass: `dotnet test --filter "FullyQualifiedName~EotG.Tests.<Area>"` (unfiltered runs are noisy — cross-check surprises with a filtered run).

IMPORTANT NOTES:
- There is known flakiness with tests in bulk vs targeted (singleton issues).
- Always inform about failing tests, but don't get sucked into them - targeted tests and errorless build is more important.

## COMPLETENESS CHECK (end of every response)

- Scope matched plan: yes/no
- New types / public APIs: none / list
- Incomplete work left: none / numbered next actions
- Build + targeted tests: pass / fail
