---
name: weekly-seo-checkin
description: Give the user a weekly digest of competitor rank changes, new pages, and AI-mention gaps using Ranks Hawk data.
---

**When to use**: user asks something like "what happened this week", "anything I should know
about my competitors", "give me my SEO digest", or opens a session with no specific ask.

**Tools, in order**:
1. `get_account_summary` — confirm domain/plan and when data last refreshed, so the digest is
   dated correctly.
2. `get_rank_change` — pull `competitorChanges`, `rankDrops`, and `ownChanges` since last cycle.
3. `find_new_page` — new competitor pages detected since the last daily check.
4. `find_ai_mention` — any new questions where AI assistants cite a competitor instead of the user.

**What to show the user**: a short digest, newest/most-actionable first:
- Competitor rank jumps/drops worth a content-meeting mention (skip noise — small moves).
- New competitor pages, especially 2+ on the same topic in one week (signals a bet on a keyword
  cluster — call this out explicitly).
- Any own-site rank changes from `ownChanges` (only if Search Console is connected).
- AI-mention gaps, if any are new this cycle.
If all four calls come back empty/quiet, say so plainly rather than padding the digest.
