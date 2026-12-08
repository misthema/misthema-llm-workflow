description: Playtest EotG from outside — drive the game via harness/gamectl.py and see via any vision-capable model
argument-hint: "<focus or scenario, optional>"
---

# Playtest mode

Playtesting **$ARGUMENTS** (general pass if empty). You drive the game from outside and see it through a vision model. You CANNOT read images yourself — never try.

## Tools

Drive: `python3 harness/gamectl.py <cmd>` (from repo root). Commands: `find · launch · shot · move · click · drag · scroll · key · type · wait-stable`. All JSON-out. Coordinates are window-relative: screenshot pixel (x,y) = mouse (x,y).

- Launch: `launch --seed 7` — defaults to **1920x1080, always** (the UI is laid out for it; other sizes scramble placement). Runs from the project dir automatically (assets need it). Takes ~30-60s to boot.
- The act-verify loop: `click|key|type` → `wait-stable` → `shot <path> --scale 1280` → verify. Ground truth for "did it work": game.log tail (`TurnProfiler`, `[Save]` lines) and pixel-diffs beat vision.
- `key`/`click` hold by default (instant taps vanish inside one frame). Done playing: `kill -TERM -- -<pid from launch>`.
- Scaled shots change the coordinate space: `shot --scale 1280` gives 1280x720, so any coordinate the vision model reports in that image must be multiplied by **1.5** before you click it. Crop with a **full-resolution** shot or your crop window lands somewhere else (and the text comes back sliced mid-word).
- **Pixel-scan beats vision for coordinates.** Buttons are HubColors fills: `ButtonBg #162230`, `ButtonPrimaryBg #1a3048`, `ButtonWarnBg #2a1a10`, `ButtonBuildBg #162a16`, standard widths 100 (or `ChipBar` 32px tall). Scanning a full-res PNG for horizontal runs of those colors and merging rows gives exact button centers. (`harness/playtest/findui.py` does exactly that, in 66 lines; it located both modal Close buttons on the first try.)
- Full-frame pixel-diffs are **noisy by default**: the background shader morphs on a timer and stars twinkle, so one verified click produced an 11%-changed frame. Diff the region you acted on, and treat `game.log` as the arbiter - `[UI]`, `Closing ...`, `[Messaging]`, `[Save]`, `[TurnProfiler]` lines prove an action landed.

## Screen geometry @ 1920x1080 (from ZoneGeometry.cs / TurnControl.cs)

- **Left rail** x 0–108, **full height** (0–1080), so the top bar starts at x 108, not x 0. A 62px "EMPIRE" brand block sits above the entries; entries are 72px tall with 6px gaps (`NavRail.BrandHeight/EntryHeight/EntryGap`). Verified entry centers, top to bottom:
  EMPIRE(1) **(54,98)** · COLONIES(2) **(54,176)** · FLEETS(3) **(54,254)** · STATIONS(4) **(54,332)** · PRODUCTION **(54,410)** · SHIP DESIGNS **(54,488)** · RESEARCH(5) **(54,566)** · DIPLOMACY(6) **(54,644)** · REPORTS(7) **(54,722)**.
  (Clicking y=156 hits COLONIES, not EMPIRE - the first probe of a session usually lands one entry off.)
- **Top bar** x 108–1920, y 0–58: "WEEK n" block is the first 160px (`TopBar.WeekBlockWidth`), then CREDITS/ALLOYS/POLYMERS/ISOTOPES/BIO/GASES, each drawn as `LABEL stock delta` where a flat delta prints `0`.
- **Right column** x 1320–1920 (600px default), y 58–1080: management panels, opened panels stay as closable tabs above the body.
- **Map** x 108–1320, y 58–1080. Clicking a hex/star opens that system's inspector in the column.
- **Map overlay switches** (`MapControlsBar`, 36x32, 8px gap, bottom-left, 12px margin): **O** (138,1030) = Ownership glow · **C** (182,1030) = Comms ranges · **T** (226,1030) = Territory overlay. Single letters are intentional; hover gives the tooltip.
- **END WEEK** 170x42, bottom-right of map, 12px margin → center **(1223, 1047)** — verified working.

### Two rail entries open center-screen MODALS, not column tabs

- **SHIP DESIGNS** -> `ShipDesignEditorPanel` 1180x730, centered in the *map band* (x ~124–1304, y ~194–944). Close button center **(525,848)**; closing logs `Closing ShipDesignEditorPanel`.
- **RESEARCH** -> `PrepWindow` 1400x900 (`WindowW/WindowH`), centered on the **screen** (x 260–1660, y 90–990), so it **covers the whole management column**. Close button center **(611,917)**.
  Consequence: while either is open, a rail click that *does* open its column panel is invisible behind the modal - verify with the log or by closing the modal first, or you will "discover" a broken panel that is only hidden.

## Keys (HexEngine InputBindings; numbers mirror rail order)

F1 diplomacy · F2 research · F3 colonies · F4 fleets · ctrl+F AI stats · F5 quicksave · F9 quickload · F12 debug overlay · F11 fog toggle (debug) · ctrl+P turn-profiler HUD · F10 self-play (dev) · P pause (no handler, harmless).

**DEAD: Space/Enter EndTurn** — bound but consumed by nothing (found 2026-10-23; stale comment in TurnControl.cs). End weeks by clicking (1223, 1047).

## Vision

You cannot see images — use any vision-capable model available to you (multimodal chat endpoint, image in, text out). Local default: **harness/VISION.md** (LM Studio `google/gemma-4-e4b` on 127.0.0.1:1234, with automatic fallback to trainbox). Whatever model you use:

- Send screenshots as base64 data-URL images, with one tight question per call.
- If the model has a thinking/reasoning mode, disable it or account for it — otherwise the answer may land in a separate reasoning field and `content` comes back null, or the whole token budget gets spent on reasoning. The flag name differs per server: `"reasoning_effort": "none"` on LM Studio, `"chat_template_kwargs": {"enable_thinking": false}` on trainbox.
- Vision models read screens well but are **unreliable at pixel coordinates** (out-of-bounds hallucinations are common). Bounds-check every coordinate against the image size, and prefer code-derived coordinates. Rule: **vision reads state, source code gives coordinates.**
- Small text: crop the region, upscale 4x + autocontrast, then ask for a character-by-character transcription.
- Best use of it: reading state and **detecting stray glyphs**. It reports a literal `?` in drawn text reliably and consistently across screenshots.
- Weaknesses seen in practice: it merges the rail brand "EMPIRE" with the top bar "WEEK 0" into one phrase; it garbles ellipsized labels (`STRTIO...` for `STATIO...`); its bounding boxes are approximate. Ask one question per call and always ask it to flag, not just transcribe.
- **Turn a vision reading into a fact with grep.** If the model reads `X ? Y`, find the string in source and check the bytes - a `?` where a separator should be is almost always a real non-ASCII char in a drawn string (em dash = `e2 80 94`).

## What to look for

**Pre-flight, before launching (5 seconds, finds most glyph bugs):** scan drawn string literals for non-ASCII, e.g.
```bash
python3 - <<'PY'
import re, pathlib
for p in pathlib.Path("EotG-sharp/Game").rglob("*.cs"):
    for i, line in enumerate(p.read_text(encoding="utf-8", errors="replace").splitlines(), 1):
        if line.lstrip().startswith("//"): continue
        for m in re.finditer(r'"(?:[^"\\]|\\.)*[^\x00-\x7f]+(?:[^"\\]|\\.)*"', line):
            print(f"{p}:{i}  {m.group(0)[:100]}")
PY
```
A hit in `Game/UI/Panels/*` or `Game/Messaging/MessageGenerator.cs` is drawn on screen (messages reach REPORTS and the notification queue); a hit in a manager's `Logger.*` call is invisible to the player. Then confirm one or two on screen.

Then play and watch for: printable-ASCII violations in drawn text (`?` glyphs where `· × →` etc. should be) · text below 14px · tooltips on hover (`move` + pixel-diff) · fog tiers at the frontier (None/Explored/Visible) · panels opening/closing cleanly from every rail entry · resource/week counters sane after END WEEK · layout breaks in the right column.

Known breakage worth re-checking each session (all observed 2026-10-23, seed 7; see [kb/playtests/2026-10-23-seed7/report.md](../../kb/playtests/2026-10-23-seed7/report.md) and its triage notes):
- **Dev HUD bleeds out from behind the rail.** `GameWorld.RenderScreen` always draws `DrawFPS(10,10)` and `Turn: n` at (10,70), plus the TurnProfiler HUD (on by default, CTRL+P toggles) at (10,90+). The rail (x 0-108) is drawn over them, so clipped yellow fragments (`TRL+P toggles)`) land on the map. Not a font bug - a placement bug. Ignore it when judging UI text, report it when judging polish.
- **Rail labels truncate** at 92px: `PRODUCTI...`, `SHIP DESI...`, `DIPLOMAC...`.
- **Column tab labels truncate** to ~6 chars once ~5-6 panels are open: `COLONI... x`, `REPOR... x`. The panel title below is still full, so it is ugly rather than broken.
- **Long names ellipsize** in list rows (home colony renders `United Terran Coalition Hom...`), and tech-tree node labels clip (`Fusion Breakthr...`, `req. exo...`).
- Singular/plural slips in aggregate lines: `1 colonies`, `1 facilities`.
- `7 powers | 0 reachable` at turn 0 with every rival's stance mood listed while no seat is located - fog-vs-information question worth re-observing.

Reuse the helpers instead of rewriting them: `harness/playtest/ask.py` (vision caller: local gemma first, trainbox fallback, answered-by backend on stderr; thinking disabled on both), `harness/playtest/crop.py` (crop + upscale for small text), `harness/playtest/findui.py` (color-rectangle finder for exact coordinates).

## Where the report goes

Write it **as you go** into `kb/playtests/YYYY-MM-DD-<slug>/report.md`, screenshots in `shots/` beside it
(`slug` = seed or scenario, e.g. `2026-10-23-seed7`), then add a row to the **Playtest logs** table in
`kb/INDEX.md`. Not the repo root, not `kb/sessions/`. Those `shots/` folders are gitignored (`.gitignore`:
`kb/playtests/*/shots/`), so the screenshots are evidence for *this* session only - every claim that should
survive must be written into the report with its filename. The log is observation with no `status` field - durable
mechanics get distilled into a `kb/wiki/` page and contested calls become ADRs, both as separate decisions.
Report as fact only what a log line or a pixel-diff confirmed; label the rest as what the vision model read.

Report findings as you go with screenshot paths + what the vision model read. Don't touch game code or git during a playtest — findings go in the report, fixes are a separate decision. Cleanup at the end: kill the game process you launched.
