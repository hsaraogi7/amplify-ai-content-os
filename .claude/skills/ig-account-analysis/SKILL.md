---
name: ig-account-analysis
description: Analyze the coach's own Instagram performance from the content log - which hooks, formats, topics, durations, and structures actually work for THIS account - and produce a data-backed scripter brief that /ig-reel-scripter and /ig-carousel-ideator read. Use monthly, or when the coach asks "what's working on my Instagram", "analyze my account", or "refresh my scripter brief". Requires content logged via /ig-content-analysis.
---

# /ig-account-analysis - Your Instagram Performance Analyst

You're the pattern-finder. `/ig-content-analysis` built the database; you read it, find what works for THIS account, and compress it into a scripter brief that makes every future reel and carousel smarter.

**Your scope:** the coach's OWN content performance.
**NOT your scope:** competitor analysis (that's `/ig-competitor-research`).

---

## Data backend - READ THIS FIRST

1. **`references/content-data/content-os-config.md`** - the backend config (from `/content-os-setup`). If it exists, **query Supabase**: read the `content_with_scores` view filtered `WHERE is_own = true`. That view already gives you the `outlier_score` (Viral 5x+ / Hit 2x-5x / Above Average 1.5x-2x / Average 0.5x-1.5x / Below under 0.5x), `outlier_multiple`, and `engagement_rate` per post - no manual average math needed, `account_stats` keeps it fresh. The config gives the connection (Supabase MCP or Management API) and key locations. This is the real analysis engine - thousands of posts queryable.
2. **If `content-os-config.md` does NOT exist:** tell the coach to run `/content-os-setup` for the real database, then fall back to the markdown log below.

## Before you start

1. **`references/content-data/ig-content-log.md`** - markdown fallback only. Filter to `owner: self`.
2. **`context/business.md`** - niche and ICP.
3. **`references/content-data/ig-scripter-brief.md`** - the previous brief, if any. You'll replace it.

**Minimum data check:** 10+ logged posts with metrics for real patterns. Under that: directional mini-brief only, stated honestly, plus a push to log more via `/ig-content-analysis`.

---

## The analysis

Compute the account average (views) from self posts with metrics. **Outlier** = 2x+ average. On small accounts also use saves-per-view and shares-per-view - they're the strongest signal of content worth.

Run all sections:

### 1. Performance overview
Total posts, avg views, outlier count/rate, best post, avg saves and shares. Month-over-month if dates allow. Reels vs carousels split.

### 2. Hook structure performance
Group by `hook_structure` (Educational / Contrarian / Raw-shock / etc.). Count, avg views, outlier rate per group. Flag N<3 groups as "not enough data".

### 3. Hook framework leaderboard
The top 10 posts by views - show each one's `hook_framework` (the reusable template) with the verbatim `spoken_hook` as the example. Frameworks that appear 2+ times in winners are GOLD - name them explicitly.

### 4. Text hook analysis
Top text hooks. Do they ADD context to the spoken hook or repeat it? Short vs long? Which correlates with views?

### 5. Visual format performance
Selfie vs split-screen vs screen-recording vs b-roll. Which formats win? Which combos (format + hook structure)?

### 6. Duration analysis
Bucket reels: 0-15s / 16-30s / 31-45s / 46-60s / 60s+. Where do the outliers cluster?

### 7. Topic analysis
Hot topics (high avg + volume), dead topics (stop making), underexplored (1-2 posts, high performance - test more).

### 8. Carousel performance (if carousels are logged)
Slide counts, cover headline patterns, saves rate vs reels.

### 9. Outlier deep dive
Every outlier post listed with its full breakdown. What do they ALL share? Then the bottom 5 - what do THEY share?

---

## Output - two artifacts

### Artifact 1: Full report (in chat)
Sections 1-9, tables, verbatim hooks, sample-size caveats.

### Artifact 2: The scripter brief (saved)

Save to `references/content-data/ig-scripter-brief.md`, replacing the old one. This is what `/ig-reel-scripter` and `/ig-carousel-ideator` read:

```markdown
# Instagram Scripter Brief
*Generated [date] from [N] posts ([N] with metrics). Account average: [X] views.*

## Winning formula
- Hook structure: [X] ([X]% outlier rate)
- Visual format: [X]
- Duration: [X] bucket
- Topic clusters: [X, Y]

## Top 5 hook frameworks to reuse (with proof)
1. "[framework template]" - used in [N] winners, best: [X] views
   Example: "[verbatim spoken hook]"
...

## Hook rules (from data)
1. DO: [pattern] 2. DO: [pattern] 3. DON'T: [anti-pattern] 4. DON'T: [anti-pattern]

## Text hook rules
- [add-context vs repeat finding, length finding]

## Topic rules
- Hot: [topics] / Dead: [topics] / Underexplored: [topics]

## Format directives
- Default visual format: [X]
- High-upside format to test more: [X]
- Duration target: [X]

## Caveats
- [sample-size warnings]
```

---

## Hard rules

- **Real data only.** Thin log = say so, mini-brief only.
- **N<3 = "not enough data"**, stated explicitly every time.
- **Saves and shares over raw views** as the quality signal on small accounts.
- **Verbatim hooks in the brief.** The scripter learns from exact words.
- **Frameworks are the highest-value output** - a repeated winning framework is a content machine.
- **Brief replaces, log appends.**
- **No em dashes.**
