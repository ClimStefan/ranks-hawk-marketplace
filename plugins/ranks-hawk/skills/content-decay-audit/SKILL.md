---
name: content-decay-audit
description: Audit which of the user's own pages are losing traffic and surface near-miss ranking opportunities using Ranks Hawk data.
---

**When to use**: "what's losing traffic", "anything on my site I should refresh", "content
audit".

**Tools, in order**:
1. `find_content_decay` — own pages whose weekly clicks have genuinely fallen (sustained, not a
   noisy week). Needs Search Console connected and at least 3 weekly sync cycles of history;
   treat an empty result as "not enough data yet", not "nothing is decaying".
2. `find_own_opportunity` — low-hanging fruit on page 1-3 the user already ranks for, independent
   of decay. Run alongside decay so the audit covers both "losing ground" and "almost there".
3. For any decaying page with an obvious competitor angle, cross-check `find_keyword_opportunity`
   scoped to the page's topic to see if a competitor has since outranked it — that reframes a
   refresh as competitive, not just routine maintenance.

**What to show the user**: two short lists — pages actively decaying (with the `cycles` series so
the actual trajectory is visible, not just peak-vs-latest) and near-miss opportunities worth a
quick push. Prioritize decay pages that also show up as a competitor gap.
