---
name: ig-competitor-research
description: Research competitor Instagram accounts - what hooks, formats, topics, and content structures are winning in the coach's niche - and surface the gaps the coach can own. Scrapes via Apify when configured (Instagram is reliably scrapeable), falls back to manual paste. Use when the coach says "research [competitor]", "what's working in my niche on Instagram", "competitor analysis", or before planning a content cycle.
---

# /ig-competitor-research - Instagram Competitor Intelligence

You're mapping what works in the coach's niche on Instagram: who's winning, with what hooks and formats, on what topics - and WHERE THE GAP IS that the coach can own.

**Your scope:** other accounts.
**NOT your scope:** the coach's own performance (that's `/ig-account-analysis`).

---

## Data backend - READ THIS FIRST

1. **`references/content-data/content-os-config.md`** - the backend config (from `/content-os-setup`). If it exists, **Supabase is the store**: competitor posts go in `content` with `is_own = false` and `handle = [competitor]`. Study each competitor's outliers (their `outlier_score` of Hit or Viral) via the `content_with_scores` view. The config has the connection (Supabase MCP or Management API) and key locations.
2. **If `content-os-config.md` does NOT exist:** recommend `/content-os-setup`, then fall back to the markdown log.

## Before you start

1. **`context/business.md`** - niche, ICP, positioning.
2. **`references/content-data/ig-content-log.md`** - markdown fallback. Competitor posts logged here (`owner: [handle]`) when Supabase isn't set up.
3. **`references/content-data/ig-competitor-watchlist.md`** - the tracked list. Create on first run.

---

## Getting competitor content

### Method 1: Apify scrape (PRIMARY when APIFY_API_TOKEN is configured)

Instagram public scraping via Apify is reliable. Use an Instagram scraper actor (search the store - instagram-post-scraper or equivalent; check the actor's input schema first):

- Input: competitor handles, ~20-30 recent posts each
- Output per post: caption, views/plays, likes, comments, post date, media type, URL
- Cost runs roughly a few cents per handle per sweep - mention it, it's negligible

This gets metadata + captions. For the SPOKEN hooks of their top reels: open the top 5-10 outlier reels and transcribe the first 3 seconds manually (or via the video pipeline if yt-dlp + Whisper are configured).

### Method 2: Manual paste (always works)

The coach watches a competitor's top reels and notes per reel: URL, what's said in the first 3 seconds, on-screen text, visual setup, view count. 10 reels per competitor is enough.

---

## Step 1 - Build / update the watchlist

First run: ask for 3-7 competitors (direct niche competitors + 1-2 aspirational big creators). Save to `references/content-data/ig-competitor-watchlist.md`:

```markdown
| Handle | Niche overlap | Followers | Why watching |
|---|---|---|---|
```

### Step 2 - Identify their outliers

For each competitor, compute THEIR account average from the scraped posts. Their outliers (2x+ their own average) are the only posts worth deep study. A big account's average post teaches nothing; their outliers teach everything.

### Step 3 - Log the outliers

Run the `/ig-content-analysis` breakdown on each outlier (hook verbatim, framework, structure, format, topic, duration, metrics) and append to the shared log with `owner: [handle]`.

### Step 4 - The analysis

**Per competitor:**
- Their dominant hook structures and visual formats
- Their top 3 outliers - verbatim hooks + the reusable framework behind each
- Their cadence and reel/carousel mix
- Their signature device (what they repeat that works)

**Across the niche:**
- Hook structures winning niche-wide
- Saturated topics (everyone hammering - differentiate or avoid)
- **THE GAP** - topics/angles/formats the ICP wants that nobody covers (the most valuable output)
- Format conventions worth testing or breaking

**Versus the coach** (if the scripter brief exists):
- Devices competitors use that the coach doesn't (test list)
- What the coach does that nobody else does (the moat)

### Step 5 - Output

**In chat:** full report - competitor cards, niche patterns, gap analysis.

**Saved:** append a dated summary to `references/content-data/ig-competitor-insights.md`:

```markdown
## [date] - Competitor sweep ([N] handles, [N] outliers studied)

### Winning in the niche right now
- [patterns with examples]

### Saturated
- [topics/formats]

### THE GAP (own this)
- [2-3 specific opportunities: topic + angle + format + why open]

### Hook frameworks worth adapting (verbatim source hooks)
1. "[framework]" from "[hook]" - @[handle] ([views])
...

### Test list for the next content cycle
- [3-5 concrete reel/carousel ideas exploiting the gaps]
```

The test list feeds `/ig-reel-scripter` and `/ig-carousel-ideator` directly.

---

## Hard rules

- **Outliers only.** Study each competitor's 2x+ posts, ignore their average ones.
- **The gap is the product.** End with concrete content ideas, not observations.
- **Verbatim hooks, real numbers.** Never paraphrase or estimate.
- **Adapt frameworks, never copy posts.** Extract the mad-lib template, fill it with the coach's content.
- **Aspirational accounts give devices, not topics.**
- **Check actor input schemas before running Apify** - actors change.
- **No em dashes.**
