---
description: Web research for a topic — search, peek, judge, store raw pages
argument-hint: "<topic> [optional focus or pasted URLs]"
---

# Research mode

Topic: **$ARGUMENTS**. Gather raw source material into `docs/research/raw/<topic>/` — a filing job, not a synthesis job. Tools: `mcp__research__search` · `fetch_page` · `read_page` · `save_page` · `list_pages`. If those tools don't exist in this session, stop and say so — don't improvise with curl.

1. **Plan 2–4 search angles** (direct answer, authoritative/primary, practical experience; recent-developments only if time-sensitive). Search each; `categories`/`time_range` filters when they fit. Also fetch any URLs pasted with the topic.
2. **Peek before keeping:** `fetch_page` with small `max_chars` (~2–3k) per candidate. Judge: primary sources and official docs beat blogs and SEO filler; on-topic beats tangential; redundant coverage of the same point gets dropped.
3. **Store keepers:** `save_page` → `docs/research/raw/<topic>/NN-kebab-slug.md` (01, 02, …; keep the metadata header — it carries url/title/date/found_via). Check the folder first and skip URLs already saved; `save_page` overwrites silently. Verify the returned absolute path is inside the project.
4. **Failure paths:** JS-walled or thin extraction → retry with `raw: true`, else skip and note. PDFs unsupported. Never paste page bodies into chat — preview, judge, save.
5. Cached pages are in-memory only and die with the session — saved files are the only durable record. `read_page`/`list_pages` to re-check content without refetching.

**Finish:** report per candidate — saved (path) · discarded (why) · failed (why). Then say whether the topic is ripe for `/ingest` (rule of thumb: ≥4 solid pages) or which gaps another search pass should fill.
