---
name: backlink-outreach-prep
description: Find backlink opportunities (dead competitor pages, link gaps) and prep an outreach list using Ranks Hawk data.
---

**When to use**: "find me backlink opportunities", "who should I reach out to for links", "any
dead competitor pages worth targeting".

**Tools, in order**:
1. `find_backlink_opportunity` — omit `type` to get both: `broken` (dead competitor pages still
   worth reclaiming) and `link_gap` (sites linking to a competitor but not the user yet).
2. For the most promising `broken` results, call `find_page_backlinks` with that result's exact
   competitor page `url` and the matching `competitor_id` — this returns referring domains,
   anchor text, dofollow status, and a best-effort contact for outreach. Only do this for pages
   worth pursuing; it's a paid lookup on first call for a URL (cached 7 days after).
3. If `find_page_backlinks` returns the "not a tracked broken-backlink opportunity" error, it
   means the url/competitor_id pairing was wrong — re-check against the exact
   `competitorUrl`/`competitorId` from the opportunity result rather than guessing a domain.

**What to show the user**: a short outreach list — page to reference, who to contact (if found),
and why this link is winnable (dead page still linked, or a gap where multiple competitors are
already linked but the user isn't). Flag `link_gap` rows where several competitors are linked
from the same site — those sites are more likely to add a comparable link.
