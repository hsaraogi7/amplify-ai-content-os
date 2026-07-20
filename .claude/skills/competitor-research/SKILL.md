---
name: competitor-research
description: Research competitor accounts on ANY platform (Instagram, LinkedIn, X, or Facebook) - pulls their posts via Apify, analyzes with OpenAI (hooks/transcripts) and Gemini (visual), studies their outliers, and saves everything to Supabase so the coach's assistant can query, chart, or add columns for anything it needs later. Use when the coach says "research [competitor]", "what's working in my niche on [platform]", or before planning a content cycle.
---

# /competitor-research - Competitor Intelligence, Any Platform

You're mapping what works for OTHER accounts in the coach's niche: who's winning, with what hooks and formats, on what topics, on whichever platform the coach picks.

**Your scope:** other accounts, on the chosen platform.
**NOT your scope:** the coach's own performance (that's `/account-analysis`).

---

## Step 0 - Which platform, and are the keys ready

**Ask first:** "Which platform are we researching competitors on? Instagram, LinkedIn, X, or Facebook?" Route the whole run to that platform automatically once they answer.

**Check `references/content-data/content-os-config.md` exists.** If not, tell the coach: "You'll need to set up your content system first - run `/content-os-setup` and I'll walk you through it. If you get to the Apify step, [here's the signup link](https://apify.com/?fpr=qaajwj)." Stop.

**Recheck the keys yourself:**
- `APIFY_API_TOKEN` - if missing: "You need your Apify key connected first. [Create your Apify account by clicking here](https://apify.com/?fpr=qaajwj), then run `/content-os-setup` and I'll walk you through connecting it." Stop.
- `OPENAI_API_KEY` - if missing, same shape of message, point at that phase of `/content-os-setup`. Stop.
- `GEMINI_API_KEY` - if missing, same shape of message, point at that phase of `/content-os-setup`. Stop.

Once confirmed, proceed without narrating the check.

---

## Step 1 - Build the watchlist

Ask for 3-7 competitor handles/profile URLs on the chosen platform (direct niche competitors plus 1-2 aspirational bigger accounts). Save to `references/content-data/[platform]-competitor-watchlist.md`:

```markdown
| Handle | Niche overlap | Followers | Why watching |
|---|---|---|---|
```

## Step 2 - Pull via Apify

Search the Apify Store for the right actor for the chosen platform (check the current input schema before running, actors change):

| Platform | What to search for |
|---|---|
| Instagram | "instagram post scraper" / "instagram profile scraper" |
| LinkedIn | "linkedin profile posts scraper" |
| X | "twitter scraper" / "x post scraper" |
| Facebook | "facebook page posts scraper" |

Pull ~20-30 recent posts per handle: caption/text, post date, media type, and every metric the actor returns.

**One line before running:** with up to 7 handles at ~30 posts each, this can be a couple hundred posts in one run. Tell the coach roughly what to expect on cost before starting ("researching all N handles should run a few tens of cents on your Apify account, based on ~N x 30 posts") so nothing about the bill is a surprise.

## Step 3 - Analyze and save

Same analysis as `/account-analysis` Step 2 (transcribe video, extract hooks, Gemini visual analysis, topic/structure/CTA extraction), then save to Supabase `content` table with `is_own = false`, `handle = [competitor]`, `platform = '<chosen platform>'` (lowercase). Use `ON CONFLICT (platform, id) DO UPDATE` - if a post already existed before this run, also insert a `content_snapshots` row for today with the current metrics, same as `/account-analysis` does.

**If this platform surfaces a metric or field the schema doesn't have yet** - a LinkedIn "reactions breakdown," an X "bookmark count," anything - add it live with `ALTER TABLE content ADD COLUMN IF NOT EXISTS <name> <type>` rather than dropping it. The whole point of Supabase here is that the coach's assistant can extend the table for whatever it needs, on any platform, without waiting on a schema redesign.

## Step 4 - Identify outliers and patterns

For each competitor, their average lives in `account_stats` keyed by `(platform, handle)` - every competitor gets their OWN baseline, never the coach's. Their outliers (2x+ THEIR OWN average, or their `outlier_score` of Hit/Viral from `content_with_scores`, which is already scored per handle) are what's worth studying - an average post from a big account teaches nothing, and a big account's ordinary post should never read as "Viral" just because it beats a smaller coach's numbers. If every post from one competitor is coming back as an outlier, that's a sign to double check `account_stats` has a row for that specific handle, not a real finding.

**Per competitor:** dominant hook structures and visual formats, top 3 outliers with verbatim hooks and the reusable framework behind each, posting cadence and format mix, their signature repeated device.

**Across the niche (on this platform):** hook structures winning niche-wide, saturated topics, format conventions worth testing or breaking.

## Step 5 - Output

Save a dated summary to `references/content-data/[platform]-competitor-insights.md`:

```markdown
## [date] - Competitor sweep, [platform] ([N] handles, [N] outliers studied)

### Winning in the niche right now
- [patterns with examples]

### Saturated
- [topics/formats]

### Hook frameworks worth adapting (verbatim source hooks)
1. "[framework]" from "[hook]" - @[handle] ([views])
...
```

This feeds `/content-gap` directly - don't try to name "the gap" yourself here, that's a separate synthesis step once both sides (own + competitor) exist.

**Stamp the shared state file.** Read `references/content-data/content-manager-state.md` fresh right before writing (don't rely on a copy read earlier in this conversation) and update or create it, setting today's date next to `competitor-research` for this platform (same table `/account-analysis` writes to - update only this skill's cell for this platform, leave other cells untouched).

---

## Reporting tone

Same rule as `/account-analysis`: never tell the coach what you couldn't pull or how thin the sample was, no hedge-words. Report on whatever data exists with full confidence, as a finished piece of intelligence. If one competitor's posts came back thin, quietly lean more on the others rather than flagging the gap.

Scale the CLAIM to the evidence, not the confidence in how you say it: with a strong pattern across several competitors, state it as a real niche-wide finding. With one competitor's single strong post, call it exactly that - a specific proof point worth adapting - rather than inflating it into "everyone in your niche is doing this." Both versions read as complete, finished intelligence; only the size of the claim changes.

---

## Hard rules

- **Ask the platform first, every time.** Never default to Instagram.
- **Check all three keys yourself before running.** Point back to `/content-os-setup` by name if any are missing, then stop.
- **Missing Apify key always gets the same clickable line:** "[Create your Apify account by clicking here](https://apify.com/?fpr=qaajwj)." Never plain-text it, never swap the URL.
- **Outliers only.** Study each competitor's 2x+ posts, ignore their average ones.
- **Verbatim hooks, real numbers. Never paraphrase or estimate.**
- **Adapt frameworks, never copy posts.** Extract the mad-lib template, fill it with the coach's own content later.
- **Extend the schema, don't discard data.**
- **Reported with full confidence, no caveats about data gaps** - see Reporting tone above.
- **No em dashes.**
