---
name: content-os-setup
description: One-time guided setup of the content data backend, following the proven step-by-step process. Walks the coach conversationally through Meta Business Manager, the Meta Developer App, the Instagram Graph API access token, the Supabase database (via MCP), the full SQL schema (content + snapshots + account_stats + scoring view), and the analysis API keys - then sets up Airtable as the content pipeline tracker. RUN THIS FIRST before any other content skill. Use when the coach says "set up content", "set up the content system", "help me set this up", or is starting the content data backend.
---

# /content-os-setup - Content Data Backend Setup (Guided)

This is THE FOUNDATION skill. Run it ONCE, before any other content skill. You walk the coach through the whole backend conversationally - they say "help me set this up" at each phase and you do the technical work.

It builds:

1. **Instagram Graph API access** - so Claude can pull the coach's OWN Instagram data programmatically (Meta Business Manager → Developer App → access token → IG User ID).
2. **Supabase** - the content database. Stores every post with full analysis. Connected to Claude Code via MCP so you never hand-write SQL for the coach.
3. **The database schema** - 3 tables + 1 scoring view + 1 auto-trigger, built in seconds from the SQL in this skill.
4. **Analysis keys** - OpenAI (Whisper transcription + hook extraction) and Gemini (visual analysis), so content gets auto-broken-down.
5. **Airtable** - the content pipeline tracker (Idea → Posted). A production board on top of the analysis database.

**Run the phases in order.** Each phase ends with a clear "what you should see" so the coach knows it worked before moving on.

---

## How to run this skill

For each phase: explain what it does in plain words, give the coach the click-by-click steps, wait for them to do their part, then do the Claude-side technical work (read the .env, run the SQL, test the connection). The coach's recurring cue is **"help me set this up"** - when they say it, read their `.env` and execute that phase's technical steps.

Keep a running `.env` in the working folder. Each phase adds values to it. Never print secret values back to the coach in plain text - confirm by name ("got your access token") not by value.

---

## PHASE 1 - Meta Business Manager

**What we're doing:** switching the coach's Instagram to a Professional account and setting up Meta Business Manager. Required before the Instagram Graph API will return any of their data.

**Coach's steps:**

1. **Switch IG to Professional:** Instagram app → Settings → Account type and tools → Switch to Professional account → choose Creator or Business (either works) → connect to a Facebook Page (create one if needed).
2. **Create Business Manager:** go to business.facebook.com → Create Account → enter business name, their name, email → finish the prompts.
3. **Connect Instagram:** in Business Manager → Settings → Accounts → Instagram accounts → Add → enter IG credentials → confirm.

**What they should see:** their Instagram listed under Business Manager → Settings → Instagram accounts, and "Professional dashboard" showing in the IG app.

**Key point to tell them:** the Instagram Graph API requires a Business/Creator account connected through Meta Business Manager. No Business Manager = no API access = no data system.

---

## PHASE 2 - Meta Developer App

**What we're doing:** creating the app that gives access to the Instagram Graph API. The app is just a container. Created once.

**Coach's steps:**

1. Go to developers.facebook.com → Get Started → agree to terms → verify (phone or email).
2. Create App → use case **Other** → app type **Business** → name it something like "My Content System" → connect it to their Business Manager account → Create App.
3. In the app dashboard → Add Products → find **Instagram Graph API** → Set Up.

**What they should see:** the app dashboard with Instagram Graph API listed as a product. Status "In Development" is fine - it does not need to be published.

**Key point:** the app is just the container that grants API access. Next phase generates the actual token.

---

## PHASE 3 - Access Token + IG User ID

**What we're doing:** generating the access token and finding the IG User ID - the two keys that power the whole data system. Use the **System User** method because that token lasts 60 days (longer and more stable than a user token).

**Coach's steps:**

1. **Create a System User:** Meta Business Settings → Users → System users → + Add → create a new system user → role **Admin**.
2. **Assign assets:** click the system user → Assigned assets tab → add with **Full access**: their Facebook Page (the one connected to Instagram) AND their App (from Phase 2).
3. **Generate the token:** click Generate token on the system user → select the app → grant these permissions:
   - `instagram_basic`
   - `instagram_manage_insights`
   - `pages_show_list`
   - `pages_read_engagement`
   - Generate token → copy it. This is the 60-day access token.
4. **Fill the `.env`** (use this template - rename to `.env` in the working folder):

```
# Meta / Instagram Graph API
META_APP_ID=            # app Settings -> Basic
META_APP_SECRET=        # same page, click Show
META_ACCESS_TOKEN=      # the system-user token from Phase 3
IG_USER_ID=             # leave blank, Claude fills this during setup

# Supabase (Phase 4)
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_ACCESS_TOKEN=
SUPABASE_PROJECT_REF=

# Analysis keys (Phase 6)
OPENAI_API_KEY=
GEMINI_API_KEY=
```

**Coach says "help me set this up."** Claude-side work:
- Read the `.env`, take `META_ACCESS_TOKEN`.
- Call the Graph API to find the IG User ID: `GET https://graph.facebook.com/v19.0/me/accounts?access_token=<token>` to get the Page, then the Page's `instagram_business_account` field gives the IG User ID.
- Write `IG_USER_ID` back into the `.env` automatically.
- Test the connection: pull the 5 most recent posts: `GET https://graph.facebook.com/v19.0/<IG_USER_ID>/media?fields=id,caption,timestamp,media_type,permalink&access_token=<token>`.

**What they should see:** a JSON response with their 5 most recent Instagram posts (ids, captions, timestamps). If that returns, the connection works.

**Key point:** the system-user token lasts 60 days. When it expires, go back to Business Settings → System Users → Generate token. The IG User ID and App ID never change.

---

## PHASE 4 - Supabase project + MCP connection

**What we're doing:** creating the Supabase database and connecting it to Claude Code via MCP, so Claude reads and writes the database directly.

**Coach's steps:**

1. Go to supabase.com → sign up → create a new project named "Content System" → pick the closest region → wait ~2 minutes.
2. **Get API credentials:** Settings → API → copy the **Project URL** and the **Anon/Public Key**.
3. **Generate an access token:** supabase.com/dashboard/account/tokens → Generate new token, name it "Claude Code" → copy it.
4. Fill into `.env`: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_ACCESS_TOKEN`. The `SUPABASE_PROJECT_REF` is the subdomain in the URL (`https://<ref>.supabase.co`).

**Coach says "help me set this up."** Claude-side work:
- Connect the **Supabase MCP server** using `SUPABASE_ACCESS_TOKEN` (if the MCP is configured in their Claude Code; if not, guide them to add it - the Supabase MCP runs via `npx -y @supabase/mcp-server-supabase` with the access token, added to their MCP config).
- Test: confirm Claude can see the "Content System" project.

**What they should see:** Claude confirming it can see their Supabase project.

**Key point:** Supabase is the database. Claude talks to it through MCP, so the coach never writes SQL themselves.

---

## PHASE 5 - Build the database (one command)

**What we're doing:** running one SQL script that builds the entire database - 3 tables, 1 scoring view, 1 auto-trigger - in seconds.

**Coach says "help me set this up."** Claude runs this exact SQL on the Supabase project (via the MCP, or via the Management API query endpoint):

```sql
-- ============ content: every post + its analysis ============
CREATE TABLE IF NOT EXISTS content (
  id              TEXT PRIMARY KEY,        -- IG media id (or generated for competitors)
  handle          TEXT NOT NULL,
  is_own          BOOLEAN DEFAULT true,    -- true = coach's account, false = competitor
  platform        TEXT DEFAULT 'instagram',
  permalink       TEXT,
  caption         TEXT,
  media_type      TEXT,                    -- VIDEO / IMAGE / CAROUSEL_ALBUM
  post_date       TIMESTAMPTZ,
  -- metrics
  views           BIGINT,
  likes           BIGINT,
  comments        BIGINT,
  shares          BIGINT,
  saves           BIGINT,
  reach           BIGINT,
  watch_time      NUMERIC,
  duration        NUMERIC,
  -- analysis fields (filled by the analysis skill)
  transcript      TEXT,
  spoken_hook     TEXT,
  hook_framework  TEXT,                    -- mad-lib template, X/Y/Z/W placeholders
  hook_structure  TEXT,                    -- Secret Reveal / Contrarian / Educational / etc.
  text_hook       TEXT,
  visual_format   TEXT,                    -- Selfie / Screen Recording / Split Screen / etc.
  audio_hook      TEXT,
  topic           TEXT,
  topic_summary   TEXT,
  content_structure TEXT,                  -- Listicle / Step-by-Step / Demo / etc.
  content_type    TEXT,                    -- Demo / Tutorial / Hot Take / etc.
  call_to_action  TEXT,
  -- carousel-specific
  slide_copy      JSONB,
  slide_count     INT,
  -- bookkeeping
  is_analyzed     BOOLEAN DEFAULT false,
  analyzed_at     TIMESTAMPTZ,
  created_at      TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX IF NOT EXISTS idx_content_handle ON content(handle);
CREATE INDEX IF NOT EXISTS idx_content_is_own ON content(is_own);
CREATE INDEX IF NOT EXISTS idx_content_views  ON content(views DESC);

-- ============ content_snapshots: one row per post per day (tracks view growth) ============
CREATE TABLE IF NOT EXISTS content_snapshots (
  id            BIGSERIAL PRIMARY KEY,
  content_id    TEXT REFERENCES content(id) ON DELETE CASCADE,
  snapshot_date DATE DEFAULT CURRENT_DATE,
  views BIGINT, likes BIGINT, comments BIGINT, shares BIGINT, saves BIGINT, reach BIGINT,
  created_at    TIMESTAMPTZ DEFAULT now(),
  UNIQUE(content_id, snapshot_date)
);

-- ============ account_stats: rolling averages, auto-updated ============
CREATE TABLE IF NOT EXISTS account_stats (
  id          INT PRIMARY KEY DEFAULT 1,
  avg_views   NUMERIC,
  total_views BIGINT,
  post_count  INT,
  updated_at  TIMESTAMPTZ DEFAULT now()
);
INSERT INTO account_stats (id, avg_views, total_views, post_count)
VALUES (1, 0, 0, 0) ON CONFLICT (id) DO NOTHING;

-- ============ content_with_scores: outlier score + engagement rate on every row ============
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
CROSS JOIN (SELECT avg_views FROM account_stats WHERE id = 1) s;

-- ============ auto-trigger: keep account_stats fresh on every content change ============
CREATE OR REPLACE FUNCTION refresh_account_stats() RETURNS TRIGGER AS $$
BEGIN
  UPDATE account_stats SET
    avg_views   = (SELECT AVG(views)  FROM content WHERE is_own = true AND views IS NOT NULL),
    total_views = (SELECT SUM(views)  FROM content WHERE is_own = true AND views IS NOT NULL),
    post_count  = (SELECT COUNT(*)    FROM content WHERE is_own = true AND views IS NOT NULL),
    updated_at  = now()
  WHERE id = 1;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS trg_refresh_account_stats ON content;
CREATE TRIGGER trg_refresh_account_stats
AFTER INSERT OR UPDATE OR DELETE ON content
FOR EACH STATEMENT EXECUTE FUNCTION refresh_account_stats();
```

**What got created:**

| Table / View | Purpose |
|---|---|
| `content` | Every post - views, likes, shares, saves, watch time + analysis fields filled later |
| `content_snapshots` | One row per post per day - tracks how views grow over 7/14/28/90 days |
| `account_stats` | Rolling average views, total views, post count - updates automatically via trigger |
| `content_with_scores` (view) | Adds the outlier score and engagement rate to every row |

**Outlier score categories** (auto-calculated in the view):

- **Viral:** 5x+ the account average views
- **Hit:** 2x to 5x the average
- **Above Average:** 1.5x to 2x
- **Average:** 0.5x to 1.5x
- **Below Average:** under 0.5x

**What they should see:** three tables in the Supabase dashboard (empty for now - they fill as content gets pulled in). Confirm the tables exist and explain what each does.

**Key point:** the database auto-calculates outliers and rolling engagement. The coach never does math - they query and get answers.

---

## PHASE 6 - Analysis keys (OpenAI + Gemini)

**What we're doing:** adding the two API keys that let `/ig-content-analysis` auto-break-down each reel: OpenAI for Whisper transcription + hook extraction, Gemini for visual analysis (on-screen text, layout, graphics).

**Coach's steps:**

1. **OpenAI:** platform.openai.com/api-keys → create a key → add $5 credit. Used for Whisper transcription + hook extraction.
2. **Gemini:** aistudio.google.com/apikey → create a key (free tier works). Used for visual analysis.
3. Add to `.env`: `OPENAI_API_KEY`, `GEMINI_API_KEY`.

**Coach says "help me set this up."** Claude-side work:
- Add the keys to the working `.env` (and `$HOME/.env` if the coach wants them globally available).
- Make sure `yt-dlp` and `ffmpeg` are installed (needed to download and process videos): check, install if missing.
- Confirm `/ig-content-analysis` can now run the full pipeline (download → transcribe → extract hook → visual analysis → write to `content`).

**What gets filled per video by the analysis skill:** `transcript`, `spoken_hook`, `hook_framework`, `hook_structure`, `text_hook`, `visual_format`, `audio_hook`, `topic`, `topic_summary`, `content_structure`, `content_type`, `call_to_action`.

**Key point:** after this, the analysis runs whenever there are new unanalyzed videos. This data powers every analysis and scripting skill.

---

## PHASE 7 - Airtable content pipeline (production tracker)

**What we're doing:** Supabase analyzes; Airtable tracks production. This board follows each piece of content Idea → Scripted → Filming → Editing → Scheduled → Posted.

**Coach's steps:**

1. airtable.com → sign in → create a base named "[brand] Content Pipeline" → rename the default table to `Content Pipeline`.
2. Create a personal access token at airtable.com/create/tokens with `data.records:read/write` + `schema.bases:read/write`, granted to this base.
3. Copy the Base ID (starts with `app`). Add to `.env`: `AIRTABLE_API_KEY`, `AIRTABLE_CONTENT_BASE_ID`.

**Coach says "help me set this up."** Claude creates the fields (via Airtable MCP or the Metadata API):

| Field | Type | Notes |
|---|---|---|
| Title | Single line text | content topic |
| Status | Single select | Idea / Scripting / Filming / Editing / Scheduled / Posted |
| Platform | Single select | Instagram / LinkedIn / Both |
| Format | Single select | Reel / Carousel / Static / LinkedIn post |
| Pillar | Single select | Education / Contrarian / Results / Behind-the-scenes |
| Hook | Long text | |
| Script | Long text | |
| Caption | Long text | |
| Topic | Single line text | |
| Source | Single select | Own winner / Niche gap / New idea |
| Post URL | URL | filled after posting |
| Date Created | Date | |

**Key point:** Supabase = the analysis brain (queryable across thousands of posts). Airtable = the production board (glanceable status). Each does what it is best at.

---

## PHASE 8 - Write the config file + verify

**Write `references/content-data/content-os-config.md`** - the file EVERY content skill reads:

```markdown
# Content OS Config

## The coach's accounts
- Instagram handle: @[handle]
- IG User ID: [id]
- LinkedIn: [profile url]

## Supabase (content database)
- Project ref: [ref]    URL: [url]
- Connected via: MCP (Supabase MCP server) [or Management API fallback]
- Tables: content, content_snapshots, account_stats | View: content_with_scores
- Own posts: WHERE is_own = true   Competitor posts: WHERE is_own = false
- Outlier score: read the outlier_score column from content_with_scores
  (Viral 5x+, Hit 2x-5x, Above Average 1.5x-2x, Average 0.5x-1.5x, Below under 0.5x)
- Keys in .env: SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_ACCESS_TOKEN

## Instagram Graph API (own-account data)
- Keys in .env: META_APP_ID, META_APP_SECRET, META_ACCESS_TOKEN, IG_USER_ID
- Token lasts 60 days - regenerate at Business Settings -> System Users

## Analysis
- OPENAI_API_KEY (Whisper + hooks), GEMINI_API_KEY (visual). yt-dlp + ffmpeg installed.

## Airtable (content pipeline)
- Base ID: [app...]   Table: Content Pipeline
- Key in .env: AIRTABLE_API_KEY
- Statuses: Idea -> Scripting -> Filming -> Editing -> Scheduled -> Posted

## Account connections (what's live)
- Apify (competitor scraping): [SET UP / NOT YET] - APIFY_API_TOKEN
- Own IG metrics: Instagram Graph API [or MANUAL weekly]
- Own LinkedIn metrics: MANUAL weekly (no practical API)
```

**Verify:** run a test query against `content_with_scores` (0 rows, no error), confirm the Airtable base, confirm the config file exists. Then tell the coach: "Backend is live. Run `/ig-content-analysis` to pull and analyze your posts, or `/ig-competitor-research` to start filling the competitor side."

---

## How the data flows (the coach should understand this)

```
PULL + ANALYZE
Instagram Graph API -> your posts -> content table (is_own=true)
/ig-competitor-research (Apify) -> competitor posts -> content table (is_own=false)
/ig-content-analysis (OpenAI + Gemini) -> fills hook/structure/topic/visual fields
        |
        v  (trigger auto-updates account_stats; the view auto-scores outliers)
ANALYZE
/ig-account-analysis -> reads content_with_scores WHERE is_own=true -> scripter brief
/ig-competitor-research -> reads content_with_scores WHERE is_own=false -> the gap
        |
        v
CREATE + TRACK
/ig-reel-scripter -> reads winning hook_frameworks -> writes new post to Airtable (Scripting)
Airtable board -> you move it: Filming -> Editing -> Scheduled -> Posted
```

Supabase = memory + analysis. Airtable = production tracking. The config file is the bridge every skill reads.

---

## Hard rules

- **Run the phases in order.** Each ends with a "what you should see" gate - do not advance until it passes.
- **"Help me set this up" is the cue** - when the coach says it, read their `.env` and do that phase's technical work.
- **The SQL is exact.** Run it verbatim - other skills expect these column and view names.
- **`is_own` is the master toggle.** Every analysis query filters on it. Outliers come from the `content_with_scores` view.
- **Never print secret values back.** Confirm by name, not by value. Keys live in `.env`, never hardcoded.
- **System-user token, 60 days.** Tell the coach the renewal step so they are not surprised when it expires.
- **Supabase via MCP is the goal.** Management API is the fallback if the MCP cannot be configured.
- **No em dashes anywhere.**
