---
name: reel-creator
description: The full reel production line, three phases in one skill, same shape as carousel-creator. Phase 1 (Angles) reads the content-gap report and presents reel-ready angles for approval. Phase 2 (Script) presents 6 hook options, the coach picks, then writes a beat-by-beat filming card, tracked in Airtable. Phase 3 (Design) builds the cover thumbnail as HTML in the coach's brand kit and renders it with headless Chrome, no image-generation key required (Gemini/nano banana is an optional background-art enhancement only). Use when the coach says "create a reel", "reel-creator", or after content-gap has produced an angle bank.
---

# /reel-creator - Angles, Script, Design - One Skill, Three Phases

Same shape as `/carousel-creator`, different content format. Runs across a conversation in three phases, gated by the coach's word each time.

```
Phase 1: ANGLES  -> coach says "the angles are good"  -> push to Airtable
Phase 2: SCRIPT   -> coach picks a hook                 -> filming card, update Airtable
Phase 3: DESIGN    -> coach says "design [reel]"          -> thumbnail + text treatment, update Airtable
```

---

## Before Phase 1 - check the keys you'll need later

Check `references/content-data/content-os-config.md` exists and `AIRTABLE_API_KEY` and `AIRTABLE_CONTENT_BASE_ID` are in `.env` - these are required, Phase 2 pushes to Airtable and can't work without them. If missing, name the one missing and point to `/content-os-setup`, then stop.

`GEMINI_API_KEY` is NOT required - Phase 3's default cover method is HTML + Chrome, no image-generation key needed. Only mention Gemini if the coach specifically wants an AI-generated photo-style cover and doesn't already have it configured.

---

## PHASE 1 - Angles

Read `references/content-data/[platform]-gap-report.md` (ask which platform if unclear, or tell the coach to run `/content-gap` first if it doesn't exist yet, and stop).

Pull every angle tagged **Reel** from the bank (plus any Carousel-tagged angle the coach wants adapted to video instead).

Present them the same way `/carousel-creator` does:

```
## Reel angles ready to build

1. [angle title] - closes: [gap] - hook direction: [line]
2. ...
```

**Wait for approval.** Once the coach confirms which angles to move forward with, push each to Airtable: `Title` = angle title, `Status` = "Angle Approved," `Platform` = the platform **in Title Case** (Instagram / LinkedIn / X / Facebook - Airtable's field uses this exact casing, not the lowercase form Supabase uses), `Format` = "Reel," `Angle` = the "closes" text AND the "why it's open" text from the gap report, both included, `Source` = "Gap report," `Date Created` = today. Tell them: "Pushed [N] angles to your pipeline. Pick one whenever you're ready to script."

**Define `[slug]` here, once, and reuse it through all three phases for this piece:** a short lowercase-hyphenated version of the angle title (e.g. "The Pricing Mistake" → `the-pricing-mistake`). Use the same slug in the Phase 3 file paths.

---

## PHASE 2 - Script

Triggered when the coach picks an angle to script. Read, before every script:

1. **`references/content-engine/framework.md`** - the hook psychology system (3-step hook formula, 6 psychology checkpoints, the 3-beat rule). This ships bundled with the kit and should always be there - read it every time. **If it's somehow missing** (moved, deleted, a partial install), don't stall the coach: use this fallback formula instead and mention once that you're running on the built-in default - Context Lean (1-2 sentences establishing the topic) → Scroll Stop (one contrasting word: but/however/yet) → Contrarian Snapback (the twist, bigger shock = better). 3-4 beats, under 45 seconds, topic clarity in the first 2 seconds.
2. **`references/voice-guide.md`** - the coach's speech patterns. If missing, ask for 3 phrases they say constantly and default to a casual, simple-vocabulary voice.
3. **`references/content-data/[platform]-scripter-brief.md`** - the coach's own winning frameworks, if it exists. Data beats theory.

**Confirm the content type:** Demo (showcasing a tool/result/build), Tutorial (step-by-step), or Everything else (hot takes, reacts, stories).

**Present 6 hook options and WAIT for the pick - do not skip this.** Build the 6 from, in priority order: the coach's own winning frameworks, niche-winning frameworks from the gap report, then the framework.md hook formula. Mix 4 best-fit plus 2 contrarian, each using a different framework:

```
## 6 Hook Options: [angle]
A) "[hook]" - Framework: [template] - Source: [own winner / niche winner / formula]
B) ...
...
F) (Contrarian) "[hook]" - ...

Pick one or more, or write your own.
```

**Once picked, generate the filming card:**

```
HOOK: [chosen line, verbatim]
[SCREEN/ACTION direction if visual changes]
[Beat] "[example sentence in the coach's voice]"
[Beat] "[example sentence]"
[Beat] "[example sentence]"
CLOSE: "[CTA or emotional payoff]"

TEXT HOOK (on-screen, first 2 sec): "[max 6 words]"
VISUAL FORMAT: [Selfie / Split-screen / Screen-recording / B-roll+words]
DURATION TARGET: [from scripter brief, default 30-45s]
CAPTION: [1-2 lines + 3-5 hashtags]
```

Beat frameworks: Demo = context -> impressive thing -> proof/scale -> payoff. Tutorial = promise -> key step -> result -> CTA. Everything else = setup -> twist -> evidence -> close. 3-4 beats max, under 45 seconds spoken, real specifics from the coach's actual business.

**Update Airtable:** `Status` = "Scripted," `Script` = the full filming card, `Hook` = the chosen hook. Tell the coach: "Scripted and saved. Say 'design [name]' when you want the cover art."

---

## PHASE 3 - Design

Triggered when the coach says "design" a reel. Check Airtable for Scripted-status rows: if there's exactly one, confirm that's the one; if more than one, ask which; **if there are none yet, tell the coach plainly they need to script something first ("nothing's scripted yet - pick an angle to script first, then come back to design it") and stop, don't guess.**

Read `references/brand-kit.md` if it exists; if not, use this exact default and keep moving: dark background, one accent color, generous white space, sans-serif headline weight. (Same default `account-analysis` and `carousel-creator` use, so a coach without a brand kit still gets one consistent look everywhere.)

A reel can't be fully designed the way a carousel can - the coach films the video - so this phase generates what CAN be produced ahead of filming:

1. **Cover thumbnail** - **default method: build it as HTML and screenshot with headless Chrome**, same approach as `/carousel-creator`'s design phase. Real text, brand colors and fonts, the text hook (max 6 words) placed with CSS so it's always sharp. Find the Chrome/Chromium binary (Mac: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`, Windows: `C:\Program Files\Google\Chrome\Application\chrome.exe`, Linux: `google-chrome` or `chromium`), render at 1080x1920 or the platform's native cover size: `"<chrome path>" --headless --disable-gpu --window-size=1080,1920 --screenshot="temp/reels/[slug]/cover.png" "file:///<absolute path to cover.html>"`. If no Chrome is found, tell the coach plainly it's needed (free at google.com/chrome) rather than silently producing a worse result.
   - **Optional enhancement:** if the coach already has Gemini/nano-banana image generation configured, generate an AI background/scene matching the hook's emotional tone and embed it behind the HTML text layer. Skip this entirely if it isn't already set up - a clean HTML/CSS cover is a complete result on its own.
2. **On-screen text treatment reference** - a short visual direction note (font weight, placement, color) matching the brand kit, for the coach to apply to their own footage.

Confirm the rendered cover matches the script exactly and nothing overflows before showing it to the coach.

Save to `temp/reels/[slug]/cover.png` and `temp/reels/[slug]/text-treatment.md`.

**Update Airtable:** `Status` = "Designed," `Platform` = still the same Title Case value from Phase 1 (don't re-derive it), `Design Notes` = the visual system used, attach the cover image to `Design Asset` if direct upload is available, otherwise give the coach the local path.

Tell the coach: "Cover art and text treatment saved. Your filming card is ready in the pipeline. Go film it."

---

## Hard rules

- **Three phases, in order, gated by the coach's word.**
- **Always present 6 hooks and WAIT for the pick in Phase 2.** Never skip straight to a filming card.
- **framework.md is read every time** - it ships with the kit so it should always be there. If it's ever missing, use the built-in fallback formula in Phase 2 rather than stalling.
- **Cards, not scripts.** Talking points to riff from, not a teleprompter.
- **Under 15 word hooks, 3-4 beats, under 45 seconds.**
- **Push to Airtable the moment angles are approved**, update the same row through its lifecycle.
- **No brand kit is not a blocker.**
- **HTML + Chrome is the default cover method, not a fallback.** No image-generation key needed, text is always sharp because it's real text. Gemini/nano-banana is an optional visual-texture enhancement only.
- **Confirm the rendered cover before shipping it.**
- **No em dashes anywhere.**
