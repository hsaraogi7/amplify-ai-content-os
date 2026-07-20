---
name: content-os-setup
description: One-time guided setup of the content data backend across every platform (Instagram, LinkedIn, X, Facebook). Walks the coach conversationally through Apify (scraping any platform, affiliate signup link included), Supabase (the database, via MCP), OpenAI (transcription + hook extraction), Gemini (visual analysis, plus an optional background-art enhancement for design), Chrome (the actual design renderer - HTML screenshotted headless, no key needed), and Airtable (the production tracker). RUN THIS FIRST before account-analysis, competitor-research, content-gap, carousel-creator, reel-creator, or content-manager. Use when the coach says "set up content", "set up the content system", "help me set this up", or is starting the content data backend.
---

# /content-os-setup - Content Data Backend Setup (Guided)

This is THE FOUNDATION skill. Run it ONCE, before any other content skill. You walk the coach through the whole backend conversationally - they say "help me set this up" at each phase and you do the technical work.

It builds:

1. **Apify access** - the scraping engine for every platform. One key covers Instagram, LinkedIn, X, and Facebook. `account-analysis` and `competitor-research` both depend on this.
2. **Supabase** - the content database. Stores every post, from any platform, with full analysis. Connected to Claude Code via MCP so you never hand-write SQL for the coach.
3. **The database schema** - built platform-agnostic from the start (a `platform` column on every row), 3 tables + 1 scoring view + 1 auto-trigger, built in seconds from the SQL in this skill.
4. **Analysis + generation keys** - OpenAI (Whisper transcription + hook extraction) and Gemini (both visual analysis of scraped content AND image generation for the design phase in `carousel-creator` / `reel-creator`).
5. **Airtable** - the content pipeline tracker (Idea → Scripted → Designed → Posted). A production board that `carousel-creator` and `reel-creator` write to directly as they work.

**Run the phases in order.** Each phase ends with a clear "what you should see" so the coach knows it worked before moving on.

---

## How to run this skill

For each phase: explain what it does in plain words, give the coach the click-by-click steps, wait for them to do their part, then do the Claude-side technical work (write the `.env`, run the SQL, test the connection). The coach's recurring cue is **"help me set this up"** - when they say it, take whatever values they've pasted and execute that phase's technical steps.

**The coach never opens, creates, or edits a `.env` file themselves.** That's a technical detail they don't need to know about. Instead: when a step says "copy the X token," tell them to paste it directly into the chat once they have it. You (Claude) then write or update the `.env` file in the project root yourself - create the file if it doesn't exist yet, add the new line if it does. This is the single biggest thing that makes this setup usable for someone who's never touched an API key: they copy-paste into a chat window, never into a text editor.

Keep a running `.env` in the working folder this way. Never print secret values back to the coach in plain text once they've given them to you - confirm by name ("got your Apify token, saved") not by value.

**Every other skill in this system checks for these keys before it runs.** If a skill can't find `APIFY_API_TOKEN`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `SUPABASE_*`, or `AIRTABLE_*` in the `.env`, it should tell the coach plainly which one is missing and point back to this skill, then stop - never guess or half-run without the key it needs.

**Whenever ANY skill flags a missing Apify key** (this one included), the message must include the same clickable line every time: "[Create your Apify account by clicking here](https://apify.com/?fpr=qaajwj)." Never rewrite this into plain unlinked text and never swap in a different URL - this is the same link everywhere it appears.

---

## PHASE 1 - Apify (the scraping engine, every platform)

**What we're doing:** getting one key that lets Claude pull public posts from Instagram, LinkedIn, X, and Facebook, for the coach's own account or any competitor's. This is what `account-analysis` and `competitor-research` both run on.

**Coach's steps:**

1. [Create your Apify account by clicking here](https://apify.com/?fpr=qaajwj), sign up (free tier works to start, scraping at volume costs a few cents per run and needs a card on file eventually).
2. console.apify.com/account/integrations → copy the **Personal API token**.
3. **Paste the token into the chat.** That's it - no file to touch.

**Coach says "help me set this up"** (or just pastes the token directly). Claude-side work:
- Write `APIFY_API_TOKEN=<value>` into `.env` in the project root (create the file if this is the first key going in).
- Test it: `GET https://api.apify.com/v2/users/me?token=<token>` - a valid response confirms the key works.
- Tell the coach which platforms this unlocks: Instagram, LinkedIn, X, Facebook - all through the same token.

**What they should see:** a JSON response with their Apify username/account details. If that returns, the key works.

**Key point to tell them:** every platform in this system runs through Apify. There is no separate signup per platform - one token, every network.

---

## PHASE 2 - Supabase project + MCP connection

**What we're doing:** creating the Supabase database and connecting it to Claude Code via MCP, so Claude reads and writes the database directly.

**Coach's steps:**

1. Go to supabase.com → sign up → create a new project named "Content System" → pick the closest region → wait ~2 minutes.
2. **Get API credentials:** Settings → API → copy the **Project URL** and the **Anon/Public Key**. Paste both into the chat.
3. **Generate an access token:** supabase.com/dashboard/account/tokens → Generate new token, name it "Claude Code" → copy it. Paste into the chat.

**Coach says "help me set this up"** (or pastes the values as they get them). Claude-side work:
- Write `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_ACCESS_TOKEN` into `.env`. Derive `SUPABASE_PROJECT_REF` yourself from the URL (it's the subdomain: `https://<ref>.supabase.co`) and save that too - don't make the coach extract it.
- **Connect the Supabase MCP server.** This is the one genuinely technical step in the whole setup - do it yourself, don't ask the coach to touch config files:
  1. Check whether an MCP server named `supabase` already exists (look for it in the Claude Code MCP list, or check `.mcp.json` / `.claude/settings.json` in the project root).
  2. If not, add it at **project scope** so it's saved for next time: `claude mcp add --transport stdio -s project supabase -e SUPABASE_ACCESS_TOKEN=<token> -- npx -y @supabase/mcp-server-supabase@latest`. This writes a `mcpServers` entry to `.mcp.json` in the project root - you don't need to hand-edit JSON, the command does it.
  3. **Tell the coach Claude Code needs to fully restart** for the new MCP to load (quit and reopen, or open a brand new chat tab - an existing chat window won't pick it up). This is a real, unavoidable step - don't skip mentioning it.
  4. After restart, test the connection: ask Claude to list Supabase projects via the MCP tool. If it can see "Content System," the connection is live.
- **If the MCP genuinely won't connect** after one retry (missing Node.js, `npx` fails, permissions issue): don't get stuck in a retry loop. Fall back to the Supabase **Management API** directly - `SUPABASE_ACCESS_TOKEN` also works as a bearer token against `https://api.supabase.com/v1/projects/<ref>/database/query` for running SQL, and every later phase in this skill (and every other skill that touches Supabase) works exactly the same way through that fallback. Tell the coach plainly: "The direct connection needs an extra step to set up, so I'm using the backup method instead - it works exactly the same for you." Never present the fallback as broken or second-class.

**What they should see:** Claude confirming it can see their Supabase project (via MCP or the Management API fallback - either counts as success).

**Key point:** Supabase is the database. Claude talks to it through MCP (or the Management API), so the coach never writes SQL or edits JSON config themselves.

---

## PHASE 3 - Build the database (one command, platform-agnostic from the start)

**What we're doing:** running one SQL script that builds the entire database - 3 tables, 1 scoring view, 1 auto-trigger - in seconds. Every table is built to hold ANY platform from day one, not just Instagram.

**Coach says "help me set this up."** Claude runs this exact SQL on the Supabase project (via the MCP, or via the Management API query endpoint):

```sql
-- ============ content: every post + its analysis, any platform, any handle ============
CREATE TABLE IF NOT EXISTS content (
  id              TEXT NOT NULL,           -- platform's native post id (or generated for competitors)
  platform        TEXT NOT NULL,           -- 'instagram' / 'linkedin' / 'x' / 'facebook'
  handle          TEXT NOT NULL,
  is_own          BOOLEAN DEFAULT true,    -- true = coach's account, false = competitor
  permalink       TEXT,
  caption         TEXT,
  media_type      TEXT,                    -- VIDEO / IMAGE / CAROUSEL_ALBUM / TEXT_POST / ARTICLE
  post_date       TIMESTAMPTZ,
  -- metrics (map each platform's native metric names onto these)
  views           BIGINT,
  likes           BIGINT,                  -- reactions on LinkedIn, likes on IG/X/FB
  comments        BIGINT,
  shares          BIGINT,                  -- reposts on X, reshares on LinkedIn
  saves           BIGINT,
  reach           BIGINT,
  watch_time      NUMERIC,
  duration        NUMERIC,
  -- analysis fields (filled by account-analysis / competitor-research)
  transcript      TEXT,
  spoken_hook     TEXT,
  hook_framework  TEXT,
  hook_structure  TEXT,
  text_hook       TEXT,
  visual_format   TEXT,
  audio_hook      TEXT,
  topic           TEXT,
  topic_summary   TEXT,
  content_structure TEXT,
  content_type    TEXT,
  call_to_action  TEXT,
  -- carousel-specific
  slide_copy      JSONB,
  slide_count     INT,
  -- bookkeeping
  is_analyzed     BOOLEAN DEFAULT false,
  analyzed_at     TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT now(),
  PRIMARY KEY (platform, id)               -- composite: the same numeric/string id can exist on two different platforms
);
CREATE INDEX IF NOT EXISTS idx_content_handle   ON content(handle);
CREATE INDEX IF NOT EXISTS idx_content_platform ON content(platform);
CREATE INDEX IF NOT EXISTS idx_content_is_own   ON content(is_own);
CREATE INDEX IF NOT EXISTS idx_content_views    ON content(views DESC);

-- ============ content_snapshots: one row per post per day (tracks view growth over repeat runs) ============
CREATE TABLE IF NOT EXISTS content_snapshots (
  id            BIGSERIAL PRIMARY KEY,
  content_id    TEXT NOT NULL,
  platform      TEXT NOT NULL,
  snapshot_date DATE DEFAULT CURRENT_DATE,
  views BIGINT, likes BIGINT, comments BIGINT, shares BIGINT, saves BIGINT, reach BIGINT,
  created_at    TIMESTAMPTZ DEFAULT now(),
  UNIQUE(content_id, platform, snapshot_date),
  FOREIGN KEY (platform, content_id) REFERENCES content(platform, id) ON DELETE CASCADE
);

-- ============ account_stats: rolling averages PER HANDLE, auto-updated ============
-- Keyed by (platform, handle) so every account - the coach's own AND every competitor - gets
-- scored against ITS OWN average, never against someone else's. This is the whole point: a
-- competitor's "outlier" has to mean "unusual for THAT competitor," not "big compared to you."
CREATE TABLE IF NOT EXISTS account_stats (
  platform    TEXT NOT NULL,
  handle      TEXT NOT NULL,
  avg_views   NUMERIC,
  total_views BIGINT,
  post_count  INT,
  updated_at  TIMESTAMPTZ DEFAULT now(),
  PRIMARY KEY (platform, handle)
);

-- ============ content_with_scores: outlier score + engagement rate, scored per handle ============
CREATE OR REPLACE VIEW content_with_scores AS
SELECT c.*,
  CASE WHEN s.avg_views > 0 THEN ROUND((c.views / s.avg_views)::numeric, 2) END AS outlier_multiple,
  CASE
    WHEN s.avg_views > 0 AND c.views >= s.avg_views * 5    THEN 'Viral'
    WHEN s.avg_views > 0 AND c.views >= s.avg_views * 2    THEN 'Hit'
    WHEN s.avg_views > 0 AND c.views >= s.avg_views * 1.5  THEN 'Above Average'
    WHEN s.avg_views > 0 AND c.views >= s.avg_views * 0.5  THEN 'Average'
    WHEN s.avg_views > 0                                   THEN 'Below Average'
  END AS outlier_score,
  CASE WHEN c.views > 0 THEN
    ROUND(((COALESCE(c.likes,0)+COALESCE(c.comments,0)+COALESCE(c.shares,0)+COALESCE(c.saves,0))::numeric / c.views) * 100, 2)
  END AS engagement_rate
FROM content c
LEFT JOIN account_stats s ON s.platform = c.platform AND s.handle = c.handle;

-- ============ auto-trigger: keep account_stats fresh per (platform, handle) on every content change ============
CREATE OR REPLACE FUNCTION refresh_account_stats() RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO account_stats (platform, handle, avg_views, total_views, post_count, updated_at)
  SELECT platform, handle, AVG(views), SUM(views), COUNT(*), now()
  FROM content
  WHERE platform = COALESCE(NEW.platform, OLD.platform)
    AND handle   = COALESCE(NEW.handle, OLD.handle)
  GROUP BY platform, handle
  ON CONFLICT (platform, handle) DO UPDATE SET
    avg_views = EXCLUDED.avg_views, total_views = EXCLUDED.total_views,
    post_count = EXCLUDED.post_count, updated_at = EXCLUDED.updated_at;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS trg_refresh_account_stats ON content;
CREATE TRIGGER trg_refresh_account_stats
AFTER INSERT OR UPDATE OR DELETE ON content
FOR EACH ROW EXECUTE FUNCTION refresh_account_stats();
```

**What got created:**

| Table / View | Purpose |
|---|---|
| `content` | Every post, any platform, any handle - `platform` + `id` together are unique - views, likes, shares, saves, watch time + analysis fields filled later |
| `content_snapshots` | One row per post per day, written by `account-analysis` / `competitor-research` on every run against a post that already existed - this is what actually makes "tracks view growth" real, not just a table sitting empty |
| `account_stats` | Rolling average views, total views, post count, PER HANDLE (not just per platform) - updates automatically via trigger |
| `content_with_scores` (view) | Adds the outlier score and engagement rate to every row, scored against THAT ROW'S OWN handle average |

**If a platform needs a column this schema doesn't have** (e.g. LinkedIn's "reposts with thoughts", X's "bookmarks"): add it live with `ALTER TABLE content ADD COLUMN IF NOT EXISTS <name> <type>;` rather than working around it. The schema is a starting point, not a ceiling - the coach's assistant should feel free to extend it as new platforms and metrics come up.

**What they should see:** three tables in the Supabase dashboard (empty for now - they fill as content gets pulled in). Confirm the tables exist and explain what each does.

**Key point, and this matters a lot:** every account gets scored against ITSELF. When `competitor-research` calls a competitor's post an outlier, that means it's unusual FOR THAT COMPETITOR - a big account's ordinary post never gets miscounted as a "viral outlier" just because it beats a smaller coach's average. If this ever reads like everything from a bigger competitor is "Viral," that's a sign the join broke, not a sign the account is unstoppable - the `account_stats` table should have one row per handle, not one row per platform.

---

## PHASE 4 - Analysis + generation keys (OpenAI + Gemini)

**What we're doing:** adding the keys that power everything downstream of scraping, plus confirming the one piece of free software the design phase runs on.

- **OpenAI** - Whisper transcription (for video/reel audio) + hook extraction from captions and transcripts. Used by `account-analysis` and `competitor-research`. Required.
- **Gemini** - **visual analysis** of scraped posts (on-screen text, layout, graphics) during `account-analysis` / `competitor-research`. Required for that. It can OPTIONALLY also generate AI background art ("nano banana") as an enhancement inside `carousel-creator` / `reel-creator`'s design phase, but that's not what actually builds the finished slides - see below.
- **Chrome (or any Chromium browser)** - this is what actually renders the finished carousel slides and reel covers. `carousel-creator` and `reel-creator` build each slide as HTML in the coach's brand colors and screenshot it headless. No API key, no signup, just needs to be installed. Most coaches already have it.

**Coach's steps:**

1. **OpenAI:** platform.openai.com/api-keys → create a key → add a few dollars of credit. Paste the key into the chat.
2. **Gemini:** aistudio.google.com/apikey → create a key (free tier is fine, this is for analysis - the optional image-generation enhancement needs billing enabled later only if the coach wants it). Paste the key into the chat.
3. **Chrome:** if not already installed, google.com/chrome (free, 2 minutes). No key, nothing to paste - just confirm it's installed.

**Coach says "help me set this up"** (or pastes the keys as they get them). Claude-side work:
- Write `OPENAI_API_KEY` and `GEMINI_API_KEY` into `.env`.
- Make sure `yt-dlp` and `ffmpeg` are installed (needed to download and process video content for transcription): check, install if missing.
- Confirm a Chrome/Chromium binary can be found on the machine (Mac: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`, Windows: `C:\Program Files\Google\Chrome\Application\chrome.exe`, Linux: `google-chrome` or `chromium` on PATH). If none is found, tell the coach to install it - the design phase depends on this, not on an API key.

**What gets filled per post by the analysis skills:** `transcript`, `spoken_hook`, `hook_framework`, `hook_structure`, `text_hook`, `visual_format`, `audio_hook`, `topic`, `topic_summary`, `content_structure`, `content_type`, `call_to_action`.

**Key point:** the coach's finished visuals come from HTML plus a screenshot, not from an image-generation API. Gemini's job here is reading content, not producing the final slides - keep that straight so the coach doesn't think a missing or free-tier Gemini key blocks their designs. It doesn't.

---

## PHASE 5 - Airtable content pipeline (production tracker)

**What we're doing:** Supabase analyzes; Airtable tracks production. This board follows each piece of content through Idea → Scripted → Designed → Posted, and `carousel-creator` / `reel-creator` write to it directly as the coach approves each phase.

**Coach's steps:**

1. airtable.com → sign in → create a base named "[brand] Content Pipeline" → rename the default table to `Content Pipeline`.
2. Create a personal access token at airtable.com/create/tokens. When picking scopes, tick these four checkboxes: **"See the data in tables"**, **"Create, edit, and delete records"**, **"See the structure of a base"**, and **"Edit the structure of a base"** (these are `data.records:read`, `data.records:write`, `schema.bases:read`, `schema.bases:write` under the hood, but the coach just needs to tick the plain-English checkboxes with those names in Airtable's UI). Grant it to the base created in step 1.
3. Copy the Base ID (starts with `app` - it's in the base's URL). Paste both the token and the Base ID into the chat.

**Coach says "help me set this up"** (or pastes the values). Claude writes `AIRTABLE_API_KEY` and `AIRTABLE_CONTENT_BASE_ID` into `.env`, then creates the fields (via Airtable MCP or the Metadata API):

| Field | Type | Notes |
|---|---|---|
| Title | Single line text | content topic / angle |
| Status | Single select | Idea / Angle Approved / Scripted / Designed / Posted |
| Platform | Single select | **Instagram / LinkedIn / X / Facebook - Title Case, exactly like this.** Supabase and file paths use lowercase (`instagram`) for the same platform - that's normal and expected, they're different systems. When writing to THIS field specifically, always use the Title Case option list above, never the lowercase form, so a duplicate option never gets created by accident. |
| Format | Single select | Reel / Carousel |
| Angle | Long text | the specific angle this piece runs on, from `content-gap` - include both the gap it closes AND why it's open, not just the title |
| Hook | Long text | |
| Script | Long text | slide-by-slide copy, or the reel filming card |
| Design Notes | Long text | brand-kit direction used for the visual generation |
| Design Asset | Attachment | the generated carousel slides / reel visual, once designed |
| Source | Single select | Gap report / Own winner / New idea - `carousel-creator` and `reel-creator` should set this to "Gap report" on every row they create, since every angle in this system comes from `/content-gap` |
| Post URL | URL | filled after posting |
| Date Created | Date | set this to today's date the moment the row is created, in Phase 1 of `carousel-creator` / `reel-creator` - don't leave it blank |

**Key point:** Supabase = the analysis brain (queryable across thousands of posts). Airtable = the production board (glanceable status). `carousel-creator` and `reel-creator` push new rows here the moment an angle is approved, then update the same row as scripting and design complete - the coach should never have to manually track status.

---

## PHASE 6 - Write the config file + verify

**Write `references/content-data/content-os-config.md`** - the file EVERY content skill reads:

```markdown
# Content OS Config

## Apify
- Key in .env: APIFY_API_TOKEN
- Powers: account-analysis, competitor-research - every platform, one token

## Supabase (content database)
- Project ref: [ref]    URL: [url]
- Connected via: MCP (Supabase MCP server) [or Management API fallback]
- Tables: content, content_snapshots, account_stats (per handle) | View: content_with_scores
- Own posts: WHERE is_own = true   Competitor posts: WHERE is_own = false
- Platform filter: WHERE platform = 'instagram' / 'linkedin' / 'x' / 'facebook' (lowercase - Airtable's Platform field uses Title Case instead, that's a separate system, don't mix the two conventions up)
- Outlier score: read the outlier_score column from content_with_scores (scored per HANDLE, not per platform - every account, including every competitor, is compared only against its own average)
  (Viral 5x+, Hit 2x-5x, Above Average 1.5x-2x, Average 0.5x-1.5x, Below under 0.5x)
- Keys in .env: SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_ACCESS_TOKEN
- Schema is extensible - ALTER TABLE to add platform-specific columns as needed, don't force-fit

## Analysis
- OPENAI_API_KEY (Whisper + hooks), GEMINI_API_KEY (visual analysis; optional nano banana background art)
- yt-dlp + ffmpeg installed

## Design rendering
- Method: HTML built per slide, screenshotted headless with Chrome/Chromium - no API key needed
- Chrome found at: [path] - if not found, coach needs to install it (google.com/chrome)

## Airtable (content pipeline)
- Base ID: [app...]   Table: Content Pipeline
- Key in .env: AIRTABLE_API_KEY
- Statuses: Idea -> Angle Approved -> Scripted -> Designed -> Posted

## Platforms live
- Instagram: [SET UP / NOT YET]
- LinkedIn: [SET UP / NOT YET]
- X: [SET UP / NOT YET]
- Facebook: [SET UP / NOT YET]
(A platform counts as "set up" once at least one account-analysis or competitor-research run has completed for it - not a separate signup step, Apify covers all four from Phase 1.)
```

**Verify:** run a test query against `content_with_scores` (0 rows, no error), confirm the Airtable base, confirm the config file exists. Then tell the coach: "Backend is live, every platform. Run `/account-analysis` to pull and analyze your own content, or `/competitor-research` to start filling the competitor side."

---

## How the data flows (the coach should understand this)

```
PULL + ANALYZE
/account-analysis      (Apify, any platform) -> your posts       -> content table (is_own=true)
/competitor-research    (Apify, any platform) -> competitor posts -> content table (is_own=false)
   both use OpenAI (transcript/hooks) + Gemini (visual) to fill the analysis fields
        |
        v  (trigger auto-updates account_stats per handle; the view auto-scores outliers against each account's own average)
GAP
/content-gap -> reads both sides -> what competitors do that you don't -> the angle bank
        |
        v
CREATE + TRACK
/carousel-creator or /reel-creator
  Phase 1: angles from the gap report -> you approve
  Phase 2: script -> pushes/updates Airtable
  Phase 3: design -> HTML built in your brand kit, screenshotted with Chrome -> Airtable
           (Gemini/nano banana is an optional background-art enhancement only, never required)
        |
        v
/content-manager knows all of this happened and when - re-runs analysis only when it's stale
```

---

## Hard rules

- **Run the phases in order.** Each ends with a "what you should see" gate - do not advance until it passes.
- **"Help me set this up" is the cue** - when the coach says it, read their `.env` and do that phase's technical work.
- **The SQL is exact.** Run it verbatim - other skills expect these column and view names. Extend with `ALTER TABLE`, don't redesign.
- **`is_own` is the master toggle. `platform` + `handle` together are the scoring key.** Every analysis query filters by platform; outliers come from the `content_with_scores` view, scored against each account's OWN average via `account_stats` (keyed by platform + handle, not platform alone). If a competitor's ordinary posts start reading as "Viral," that's this join breaking, not a real finding - flag it, don't report it as-is.
- **The coach never touches `.env`, `.mcp.json`, or any config file directly.** They paste values into chat; you write the files. This is the single most important rule for a non-technical audience - don't regress to "add this to your .env" phrasing anywhere.
- **One Apify token, every platform.** Don't make the coach think they need separate scraping setup per network.
- **Gemini is for analysis, not for the finished design.** The design phase in `carousel-creator` / `reel-creator` runs on HTML + Chrome by default. Don't let the coach think a missing or free-tier Gemini key blocks their visuals - it doesn't.
- **Never print secret values back.** Confirm by name, not by value. Keys live in `.env`, never hardcoded.
- **Every downstream skill checks these keys itself before running**, and points back here by name if one is missing - never assumes setup happened.
- **Supabase via MCP is the goal.** Management API is the documented fallback if the MCP genuinely won't connect after one retry - present it as equally valid, not as a broken path.
- **No em dashes anywhere.**
