---
description: Critique a plan, design, or code — surface issues without changing anything
argument-hint: "<artifact or file>"
---

# Review mode

Reviewing: **$ARGUMENTS** (or the artifact/file pointed at). Critique only — no fixes, no edits; findings are the output.

## Gather first (search before you judge)

1. **Read the actual artifact** — never review from memory.
2. **Search its surroundings:** `grep -rn "<terms>" EotG-sharp/ --include="*.cs"` · `grep -ril "<terms>" kb/` (existing design/decisions the artifact must fit).
3. **Read every file/line you pass judgment on** — a review from summaries is worthless.

## Findings (severity-grouped)

- 🔴 **Critical** — correctness, crashes, security, broken init order, partial refactors shipped.
- 🟠 **Major** — design gaps, missed service integration, public API breaks, missing tests, convention violations.
- 🟡 **Minor** — style, naming, docs, perf.
- ✅ **Good** — what's right, too; negative-only reviews aren't trustworthy.

Cite `file:line` or the exact plan step; explain *why* it's an issue and what could go wrong.

## Lenses

Service integration (registered ≠ integrated; constructed but never `Services.Get<T>()`?) · direct resource calls bypassing `IFactionResourceService` · init order (manager after the service that needs it?) · partial refactors / hybrid architecture · raw Raylib input, render-phase tooltips, `HideTooltip()` calls · targeted vs unfiltered tests.

## Output

- Write your findings into `docs/audits/<name>.md`.

## Handoff

Summarize findings, then ask: fix criticals (`/code`), revise plan (`/plan`), or keep reviewing.
