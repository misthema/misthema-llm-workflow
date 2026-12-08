---
description: Find and fix a root cause — reproduce, diagnose, minimal fix, regression test
argument-hint: "<symptom or error>"
---

# Debug mode

Fixing: **$ARGUMENTS** — root cause, not symptom.

## Gather first (search before you theorize)

1. **Search the symptom's nouns:** `grep -rn "<terms>" EotG-sharp/ --include="*.cs"` · `grep -ril "<terms>" kb/` (known gotchas live there).
2. **Read the code path yourself** — where the trigger enters, how the data flows. Search results are pointers; the code wins.
3. **KB pre-flight:** kb/ hits often name the exact partial refactor or documented gotcha behind the bug; `status: stub` = "known but undocumented".

## Process

1. **Reproduce.** Pin the exact trigger; a failing test becomes the regression test.
2. **Known bug sources here:**
   - **Init order / circular deps** — NRE on first turn processing, null service fields (e.g. `_colonyProvider`). Fix: manager first → pass to service ctor → then `Initialize()`; register services *before* initializing dependent managers (else silent nulls — the `MovesLeft=0` bug).
   - **Partial refactors** — direct calls beside a half-integrated service (e.g. `faction.AddResources()` bypassing `IFactionResourceService`). Symptom often means a refactor was never completed.
   - **Tooltip phase / raw Raylib input** — tooltips fired during render are invisible to the pipeline; raw `Raylib.Get*` bypasses input layers.
   - **Test noise** — unfiltered `dotnet test` collides on shared static state; cross-check surprising failures with a filtered run.
3. **Minimal fix.** Change as little as possible; mirror surrounding style; no opportunistic refactors (`/plan` instead).
4. **Regression test + verify:** test that fails before / passes after; targeted tests only: `dotnet test --filter "FullyQualifiedName~EotG.Tests.<Area>"`; then `dotnet build`.

## Hard stops

- The fix would change a public API or affect other systems.
- The "root cause" is actually a design flaw → suggest `/plan`.
