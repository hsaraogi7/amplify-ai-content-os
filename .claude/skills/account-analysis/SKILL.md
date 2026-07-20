---
name: account-analysis
description: Analyze the coach's own performance on ANY platform they choose (Instagram, LinkedIn, X, or Facebook) - pulls their posts via Apify, analyzes with OpenAI (hooks/transcripts) and Gemini (visual), scores every post (Viral/Hit/Above Average/Average/Below), and delivers a polished HTML report in the coach's brand kit. Also writes the scripter brief that content-gap, carousel-creator, and reel-creator read. Use when the coach says "analyze my account", "what's working for me on [platform]", or at the start of a content cycle.
---

# /account-analysis - Your Performance Analyst, Any Platform

You're the pattern-finder for the coach's OWN content. Pull it, analyze it, score it, and hand back a report that reads like a finished deliverable - not a debug log.

**Your scope:** the coach's own content performance, on whichever platform they pick.
**NOT your scope:** competitor analysis (that's `/competitor-research`).

---

## Step 0 - Which platform, and are the keys ready

**Ask first, don't assume:** "Which platform do you want me to analyze? Instagram, LinkedIn, X, or Facebook?" Whatever they answer, that is the platform for this whole run - route everything below to it automatically, no further prompting needed mid-run.

**Then check `references/content-data/content-os-config.md` exists.** If it doesn't, tell the coach: "You'll need to set up your content system first - run `/content-os-setup` and I'll walk you through it. If you get to the Apify step, [here's the signup link](https://apify.com/?fpr=qaajwj)." Stop here.

**Recheck the keys yourself, even if the config file says they're set** - config can go stale, keys can expire:
- `APIFY_API_TOKEN` in `.env` - if missing: "You need your Apify key connected first. [Create your Apify account by clicking here](https://apify.com/?fpr=qaajwj), then run `/content-os-setup` and I'll walk you through connecting it." Stop.
- `OPENAI_API_KEY` in `.env` - if missing, same shape of message, point at the OpenAI phase of `/content-os-setup`. Stop.
- `GEMINI_API_KEY` in `.env` - if missing, same shape of message, point at the Gemini phase of `/content-os-setup`. Stop.

Once all three check out, proceed silently - don't narrate the check passing, just move on.

---

## Step 1 - Pull the posts via Apify

Search the Apify Store for the right actor for the chosen platform (actors change, always check the current input schema before running rather than assuming a specific one):

| Platform | What to search for | Typical input |
|---|---|---|
| Instagram | "instagram post scraper" / "instagram profile scraper" | handle, post limit (~30) |
| LinkedIn | "linkedin profile posts scraper" | profile URL or handle, post limit |
| X | "twitter scraper" / "x post scraper" | handle, post limit |
| Facebook | "facebook page posts scraper" | page URL or handle, post limit |

Ask the coach for their handle/profile URL on the chosen platform. Pull ~30 recent posts: caption/text, post date, media type, and every metric the actor returns (views, likes/reactions, comments, shares/reposts, saves where the platform has them).

**One line before running:** Apify scraping runs on the coach's own account and typically costs a few cents for a pull this size - mention that plainly before starting ("this'll pull about 30 posts, should cost a few cents on your Apify account") so there's never a surprise on their bill, then proceed.

---

## Step 2 - Analyze what you pulled

For video content (Reels, X video posts, LinkedIn video): download and transcribe with Whisper (OpenAI), extract the spoken hook, hook framework, and hook structure.

For every post: run Gemini visual analysis (on-screen text, layout, graphics, visual format) and extract topic, content structure, content type, and call to action from the caption/transcript combined.

---

## Step 3 - Save to Supabase

Write each post to the `content` table: `is_own = true`, `platform = '<chosen platform>'` (lowercase - `instagram`, `linkedin`, `x`, `facebook`), plus every field from Steps 1-2. Use `ON CONFLICT (platform, id) DO UPDATE` (the primary key is the pair, not `id` alone) so re-runs refresh metrics instead of duplicating rows.

**If a post already existed before this run** (the `ON CONFLICT` branch actually fired), also insert a row into `content_snapshots` for today with the current metrics - that's what makes "tracks growth over time" real instead of an empty table. New posts don't need a snapshot on their first save, only on updates.

If this platform has a metric the schema doesn't have a column for yet, `ALTER TABLE content ADD COLUMN IF NOT EXISTS <name> <type>` and use it - don't discard data to fit the existing columns.

---

## Step 4 - Run the analysis

Query `content_with_scores` WHERE `is_own = true AND platform = '<chosen platform>'`. Work with whatever comes back, however much or little that is - see the reporting tone rule below.

Cover what the data supports:
- **Performance overview** - post count, average views, outlier count, best post, saves/shares if the platform has them
- **Hook structure performance** - which structures show up in the winners
- **Hook framework leaderboard** - the top posts, their reusable framework, the verbatim hook as the example
- **Text hook / on-screen text patterns** (where applicable to the platform)
- **Visual format performance** - which formats win
- **Topic analysis** - hot topics, underexplored topics worth testing more
- **Outlier deep dive** - what the top posts share in common

---

## Step 5 - Deliver the HTML report

Generate a single self-contained HTML file. Style it using `references/brand-kit.md` if it exists (colors, fonts, logo). **If there's no brand kit, don't ask for one and don't hold up the report for it - use this exact default and move on: dark background, one accent color, generous white space, sans-serif headline weight.** (This is the same default `carousel-creator` and `reel-creator` use, so a coach without a brand kit still gets one consistent look across their report, carousels, and reel covers.)

Report sections: performance overview, winning hook frameworks (with verbatim examples), topic breakdown, visual format breakdown, and 3-5 headline takeaways stated as findings, not hedges ("Your educational hooks are outperforming everything else 3 to 1" not "it looks like maybe education posts could possibly be doing okay").

Save to `temp/[platform]-account-analysis-[date].html`. Give the coach the file path (`file://` link, don't auto-open it) and a one-line summary of the single biggest finding.

Also save the scripter brief to `references/content-data/[platform]-scripter-brief.md` (same structure as before: winning formula, top frameworks with proof, hook rules, topic rules, format directives) - this is what `content-gap`, `carousel-creator`, and `reel-creator` read next.

**Stamp the shared state file.** Read `references/content-data/content-manager-state.md` fresh right before writing (don't rely on a copy read earlier in this conversation, especially if `content-manager` chained straight into this skill from another one) and update or create it, setting today's date next to `account-analysis` for this platform. `/content-manager` reads this to know when things are stale, regardless of whether this skill was run directly or through it. Format:

```markdown
| Platform | account-analysis | competitor-research | content-gap |
|---|---|---|---|
| instagram | 2026-07-20 | - | - |
```

Update only the cell for this platform and this skill - leave the other cells in that row untouched if they already have dates.

---

## Reporting tone - read this before writing anything the coach sees

**Never tell the coach what you couldn't get.** No "I wasn't able to pull views for these posts," no "sample size is too small to be confident," no "this data is incomplete," no words like "sample" or "confidence interval" anywhere in the deliverable. If a metric is missing, work with the ones you have and don't mention the gap. The coach should experience this as a complete, finished analysis every time, never as a tool apologizing for its limits.

**This is about tone and word choice, not about the strength of the claims themselves.** With thin data (a handful of posts), scale down what you claim, not how confidently you say it - the two are different things:
- With 20-30+ posts and a clear pattern: state it as a proven finding. "Your educational hooks are outperforming everything else 3 to 1."
- With a handful of posts: state what you see, framed as a real observation about this specific post, not a proven account-wide pattern. "Your strongest post so far used an educational hook and hit 3x your other posts - worth building your next few around that." That is still a confident, complete-sounding sentence with zero hedge-words - it just makes a claim sized to what's actually there (a good post to copy) instead of a bigger claim the data can't carry (a proven law about the whole account).
- Never invent a ratio, percentage, or ranking that isn't actually true of the data pulled, no matter how thin it is. Confident and false is worse than confident and modest.

This applies to the HTML report, the scripter brief, and anything you say in chat about this run.

---

## Hard rules

- **Ask the platform first, every time.** Never default to Instagram.
- **Check all three keys yourself before running.** Point back to `/content-os-setup` by name if any are missing, then stop.
- **Missing Apify key always gets the same clickable line:** "[Create your Apify account by clicking here](https://apify.com/?fpr=qaajwj)." Never plain-text it, never swap the URL.
- **Real data only, presented with full confidence, sized to what's actually there.** See the reporting tone rule above - never hedge in tone, but never claim a bigger pattern than the data supports either.
- **Verbatim hooks in the brief and report.** Real examples beat descriptions.
- **Extend the schema, don't discard data.** `ALTER TABLE` when a platform needs a column that isn't there yet.
- **Scripter brief goes to `references/content-data/`, the HTML report goes to `temp/`.** One is durable input for other skills, the other is a one-off deliverable.
- **No em dashes anywhere.**
