---
name: find-next-content-target
description: Recommend the single best keyword/content opportunity and build its content brief using Ranks Hawk data.
---

**When to use**: "what should I write next", "give me a content brief", "what's my best keyword
opportunity" — the core "Monday morning, what does my writer work on" job.

**Tools, in order**:
1. `find_keyword_opportunity` — optionally scoped to one `competitor_domain` or
   `min_search_volume` if the user named one. Results already carry `clusterId`/`clusterLabel`
   (topic-pod grouping) and a `decisionCard` (create/improve/fix-title/consolidate/monitor).
2. Pick the best candidate: prefer results tagged both `gap` and `beatable`, highest volume,
   and — when several keywords share a `clusterId` — pitch the whole pod as one piece, not one
   keyword at a time.
3. `get_content_brief` — pass the chosen result's own fields straight through (`keyword`,
   `search_volume`, `keyword_difficulty`, `intent`, `page_format`, `top_result_signals`,
   `people_also_ask_questions`). This does no new lookup — it only synthesizes from what
   `find_keyword_opportunity` already returned, so never skip step 1 to call this directly.
4. If the brief comes back `null`, say the SERP data isn't backfilled yet (weekly cycle) —
   that's not a failure, just not ready — and offer the next-best candidate instead.

**What to show the user**: the recommended keyword/pod with its reasoning (why this one, not a
longer list), then the brief's outline, entities, and PAA questions ready to hand to a writer.
