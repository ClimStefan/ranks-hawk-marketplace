---
name: competitor-deep-dive
description: Profile a single named competitor — keyword overlap pattern, content strategy, and best-performing page — using Ranks Hawk data.
---

**When to use**: user names a specific competitor ("what is Semrush doing that I'm not",
"compare me to ahrefs.com") or asks how market-wide vs. one-off a keyword trend is.

**Tools, in order**:
1. `list_competitors` — confirm the exact tracked domain matching what the user named (don't
   guess a domain spelling).
2. `get_keyword_overlap` — see whether the keywords this competitor ranks for are an `ALL`/market
   -wide pattern or mostly unique to them (`1 OF N`) — frames whether a gap is worth chasing
   broadly or is this competitor's specific bet.
3. `find_content_opportunity` scoped to that `competitor_domain` — their Money Pages: which pages
   earn the most from the fewest articles. Prioritize results with high `buyerIntentShare`
   (BOFU/MOFU) over high-traffic TOFU pages that don't convert.
4. For their single best page, `scan_url` on it for the full keyword-level breakdown — this is a
   live, rate-limited call, so use it on the one page worth the detail, not every candidate.

**What to show the user**: a short profile — their overlap pattern, their best-performing content
strategy (which page, why it works, buyer-intent angle), and the one keyword/page worth a direct
response.
