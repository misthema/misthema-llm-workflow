---
description: Convert raw research pages into a skimmable digest + index
argument-hint: "<topic>"
---

# Ingest mode

Topic: **$ARGUMENTS**. Convert `docs/research/raw/<topic>/` into one skimmable digest. Raw files are ground truth — read them all, never rewrite them.

1. Read every file in `docs/research/raw/<topic>/` (front-matter has url/title/date/found_via). Folder missing or empty → stop and point to `/research <topic>`.
2. Write `docs/research/digests/<topic>.md`, in this order, lean prose:
   - **TL;DR** — 3–5 sentences, the actual takeaways
   - **Key findings** — numbered, each with source link(s)
   - **By theme** — short sections; keep numbers, tables, and commands worth having verbatim
   - **Disagreements** — where sources contradict, say so plainly instead of averaging
   - **Open questions** — what the raw material didn't answer
   - **Sources** — kept (why relevant) · dropped (why)
3. Update `docs/research/INDEX.md` (create if missing, kb-style): one line per topic — topic · digest path · status (`raw`/`digested`) · date · one-line what-it-covers.

**Anti-rot:** the digest is the "what", raw files are the evidence. Nothing goes in the digest without a source behind it.

**Finish:** report digest path, pages used vs skipped, index updated.
