# Amplify AI Content OS

Built for **SGR 2026 (Amplify)** by Harsh Saraogi and Chiranjivi Kothekar of **Bloody Marketers**.

This is a starter AI assistant for coaches - it plugs into Claude and instantly knows how to interview you about your business, help you research what's working in your niche, and script Instagram reels and carousels. No coding. No technical background needed. Just follow the steps below.

---

## Step 0 - Get Claude Code (5 min, do this first)

You need **Claude Code**, the free tool that lets your AI assistant read files and run skills like the ones in this kit.

1. Install [Node.js](https://nodejs.org) if you don't already have it (just click through the installer, defaults are fine).
2. Open your computer's terminal (Mac: search "Terminal". Windows: search "Command Prompt" or use the terminal inside Antigravity/VS Code if you have it).
3. Paste this and hit enter:
   ```
   npm install -g @anthropic-ai/claude-code
   ```
4. Type `claude` and hit enter. It'll ask you to log in with your Claude account (free or paid both work - paid gets you more usage).

That's it. You now have an AI assistant that can read this whole folder.

---

## Step 1 - Download this kit

Ask ANYONE with a terminal to run this one line for you (or do it yourself, it's copy-paste):

```
git clone https://github.com/hsaraogi7/amplify-ai-content-os.git
cd amplify-ai-content-os
claude
```

No GitHub account needed. If `git` isn't installed, click the green "Code" button on this page on GitHub, choose "Download ZIP", unzip it, then open a terminal inside that unzipped folder and type `claude`.

---

## Step 2 - Build your AI assistant (15-20 min)

Once Claude Code is open inside this folder, type:

```
/my-business
```

Your assistant will interview you - your niche, your ideal client, what you sell, your goals. Answer honestly and specifically. At the end it writes your own `CLAUDE.md` and context files, so from that point on, every session it already knows who you are and what you're building.

**Do this with a real conversation, not one-word answers.** The better the interview, the better everything downstream gets.

---

## Step 3 - Set up your content backend (30-45 min, can be done at home if the room runs out of time)

```
/content-os-setup
```

This walks you, phase by phase, through connecting:
- **Supabase** (free) - the database that stores and scores your content
- **Airtable** (free) - your production tracker, idea to posted

It tells you exactly what to click, waits for you, then does the technical setup itself. If you only get through Supabase + Airtable today, that's enough to start - the Instagram Graph API and analysis-key phases can wait until you're home.

---

## Step 4 - Run your first content sprint

```
/content-sprint
```

This is the one to run in the workshop. One command, about 60-90 minutes, four phases:
1. A quick sweep of what's working in your niche right now (no paid tools needed)
2. Turns that into 5-7 sharp content angles specific to YOUR business
3. Scripts your top 2-3 picks into ready-to-film reel cards or carousel slide decks
4. Saves everything into your own content bank

You leave with actual scripts, not just ideas. Film them, post them, that's the win.

---

## What else is in here

| Skill | What it does | When to use |
|---|---|---|
| `/my-business` | Builds your whole assistant from one interview | First thing, once |
| `/content-os-setup` | Connects Supabase + Airtable | Once, early |
| `/content-sprint` | The full research-to-script workshop flow | Anytime you need a content bank |
| `/ig-competitor-research` | Deeper niche research (works with or without Apify) | When you want more than the quick sweep |
| `/ig-account-analysis` | Finds what's actually working on YOUR account | Once you've got 10+ posts logged |
| `/ig-carousel-ideator` | 7 carousel topics for the week | Weekly, once your data's flowing |
| `/ig-reel-scripter` | 6 hook options -> a filming card | Any time you have a topic and need a script |
| `/ig-carousel-writer` | Slide-by-slide carousel copy | Any time you have a topic and need slides |

Everything reads from `context/business.md` (built by `/my-business`) and `references/voice-guide.md` (optional, sharpens your voice further). Content logs and briefs save into `references/content-data/` as you go, so each skill gets smarter the more you use it.

---

## If you get stuck

Ask your assistant. Literally type "I'm stuck, what do I do next" - it can read this whole folder and tell you.

This kit is a starting point, not the finished system. It's the same core engine Bloody Marketers builds custom for paying clients - if you want the full build (your own account analysis pulling real Instagram data, YouTube and LinkedIn systems, a fully trained voice, ongoing support), that's a separate conversation. Find Harsh or Chiranjivi at SGR, or reach out after.
