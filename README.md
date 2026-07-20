# Amplify AI Content OS

**Super Growth Retreat (SGR) 2026**, theme: **Amplify**
A collaboration between **Tribe Building Mastermind (TBM)** and **Bloody Marketers**.

This is a free, complete AI content system for coaches: your own AI assistant that researches your niche, finds your competitive gap, and writes ready-to-post carousels and reels in your voice and your brand. No coding. No technical background needed. Just follow the steps below in order.

Built by Bloody Marketers as a gift to the Amplify community and given away here so anyone can use it, not just SGR attendees. If you're one of the 60+ coaches who watched this get built live on stage, welcome - this is the exact kit.

---

## Step 0 - Get Claude Code (5 min, do this first)

You need **Claude Code**, the free tool that lets your AI assistant read files and run skills like the ones in this kit.

1. Install [Node.js](https://nodejs.org) if you don't already have it (just click through the installer, defaults are fine).
2. Open your computer's terminal (Mac: search "Terminal". Windows: search "Command Prompt" or use the terminal inside your code editor if you have one).
3. Paste this and hit enter:
   ```
   npm install -g @anthropic-ai/claude-code
   ```
4. Type `claude` and hit enter. It'll ask you to log in with your Claude account (free or paid both work - paid gets you more usage).

That's it. You now have an AI assistant that can read this whole folder.

---

## Step 1 - Download this kit

```
git clone https://github.com/hsaraogi7/amplify-ai-content-os.git
cd amplify-ai-content-os
claude
```

No GitHub account needed. If `git` isn't installed, click the green "Code" button on this page, choose "Download ZIP", unzip it, then open a terminal inside that unzipped folder and type `claude`.

---

## Step 2 - Set up your content backend (20-30 min, once)

```
/content-os-setup
```

One guided conversation walks you through everything, in order: **Apify** (the scraping engine, works across Instagram, LinkedIn, X, and Facebook), **Supabase** (your content database), **OpenAI** and **Gemini** (analysis), **Chrome** (what actually renders your finished carousel slides and reel covers - free, no key needed), and **Airtable** (your production tracker).

You never open, create, or edit a config file yourself. When a step says "copy this key," you paste it into the chat and Claude saves it for you. That's the whole technical part.

---

## Step 3 - Run the system

Once setup is done, here's the order that actually gets you from nothing to a finished, ready-to-post piece of content:

```
/account-analysis      -> pick a platform, this scores every post you've made (Viral / Hit / Above Average / Average / Below)
/competitor-research    -> pick 3-7 competitors on that platform, this finds what's actually working for them
/content-gap            -> compares both reports and hands you a ranked bank of content angles
/content-manager        -> the front door from here on - it knows what's fresh, routes you to the next step, and skips re-running research that's still recent
   -> /carousel-creator  -> angles, then script, then a real designed carousel (built as HTML, screenshotted, done)
   -> /reel-creator      -> angles, then 6 hook options to pick from, then a filming card and cover art
```

**In practice, once setup is done, `/content-manager` is the only command you need to remember.** It knows whether your research is stale, refreshes it automatically when it needs to, and asks what you want to make.

---

## What's in the kit

| Skill | What it does |
|---|---|
| `/content-os-setup` | One-time backend setup - Apify, Supabase, OpenAI, Gemini, Chrome, Airtable |
| `/account-analysis` | Scores your own content on any platform, delivers a polished report in your brand |
| `/competitor-research` | Studies competitor outliers on any platform, saves everything to your database |
| `/content-gap` | Reads both reports, names your specific gap, and hands you ranked content angles |
| `/content-manager` | The orchestrator - knows what's fresh, routes you, never makes you re-run what's already done |
| `/carousel-creator` | Angles -> script -> a fully designed carousel, tracked in Airtable start to finish |
| `/reel-creator` | Angles -> 6 hook options -> filming card -> cover art, tracked in Airtable start to finish |

Every skill checks its own required keys before running and tells you exactly what's missing and how to get it - you're never left guessing why something didn't work.

---

## If you get stuck

Ask your assistant directly - type "I'm stuck, what do I do next" and it can read this whole kit and tell you.

This is a real, complete system, not a stripped-down demo - but it's also the starting point for what Bloody Marketers builds fully custom for paying agency and coaching clients (deeper account history, multi-brand support, hands-on onboarding, ongoing support). If that's what you need next, that's a separate conversation - find Bloody Marketers or the TBM team to talk.

---

**SGR 2026 · Amplify**, hosted by Tribe Building Mastermind, built by Bloody Marketers.
