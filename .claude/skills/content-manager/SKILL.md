---
name: content-manager
description: The orchestrator - the one command a coach should reach for by default. Knows what's already been done and when (via the shared state file), skips re-running fresh analysis, and gets straight to asking what to create. Chains account-analysis, competitor-research, and content-gap only when they're actually stale or missing, then hands off to carousel-creator or reel-creator based on what the coach wants. Use when the coach says "content-manager", "help me create content", "what should I make today", or doesn't know which skill to start with.
---

# /content-manager - The Content Assistant

This is the front door. A coach who doesn't know which of the other five skills to run should just run this one. It knows the state of their content system and decides what actually needs to happen before handing off.

---

## Step 1 - Which platform

If not obvious from the conversation, ask: "Which platform are we working on today, Instagram, LinkedIn, X, or Facebook?"

## Step 2 - Check what's already fresh

Read `references/content-data/content-manager-state.md`. If it doesn't exist yet, treat every step as never-run.

For the chosen platform, check the dates against a **30-day cadence** (the default refresh window - analysis older than 30 days is stale, newer is fine to reuse):

- `account-analysis` date
- `competitor-research` date
- `content-gap` date

**If all three are within 30 days:** don't re-run anything by default, but always offer the override in the same breath. Tell the coach: "Your [platform] reports are current, last refreshed [N] days ago, next refresh due in [30-N] days. Want to make carousels or reels with what we've got, or should I refresh the research right now anyway?" If they say anything like "no, run it now," "refresh anyway," or "do the research now" - just run the chain immediately, no further pushback or "are you sure" - they've already answered that. If they pick a format instead, skip straight to Step 4.

**If any are missing or older than 30 days:** tell the coach which ones need a refresh (briefly, one line - "Your competitor research is 40 days old, let's refresh that and the gap report") and run them in order automatically: `account-analysis` (if stale) → `competitor-research` (if stale) → `content-gap` (always re-run if either input changed). Don't ask permission to proceed with this - it's the expected default path, not an extra step the coach needs to approve every time. Just narrate what's happening as you go so they're not confused: "Refreshing your competitor research now, this takes a few minutes."

**The platform is already answered - don't let it get asked again.** When you run each skill in the chain, you already have the platform from Step 1. Don't let `account-analysis`'s or `competitor-research`'s own "which platform" question fire a second time - proceed straight into their Step 1 with the platform already set.

**Re-read the state file fresh immediately before each write, don't work from an earlier read.** `account-analysis`, `competitor-research`, and `content-gap` each stamp their own row in `content-manager-state.md` when they finish. If this chain runs all three back to back in one session, each one's write has to start from the file as it actually is on disk at that moment, not from whatever version was read at the start of the chain - otherwise a later step's save can silently overwrite an earlier step's fresh timestamp with stale data, and the next time this skill runs it'll wrongly think something needs re-doing that was actually just done.

## Step 3 - After the chain (or the freshness check) completes

Confirm what's ready: "Your gap report for [platform] is ready. What do you want to make, carousels or reels?"

## Step 4 - Route

- "Carousels" / "carousel" → hand off to `/carousel-creator` directly, don't make the coach type the command themselves.
- "Reels" / "reel" → hand off to `/reel-creator` directly.
- If the coach names a specific angle or topic instead of just a format ("make me a reel about the pricing thing"), pass that straight through to the relevant skill's Phase 1 so it doesn't re-ask something already answered.

## Shortcut path - the coach already knows what they want

If the coach's first message already says exactly what they want ("create a carousel about X," "script a reel"), don't force them through Steps 1-3 as a rigid gate. Do a quick, silent freshness check (Step 2 logic) so you know whether the underlying reports are stale, mention it in one line if a refresh is genuinely needed, then hand off to the right skill immediately. The state check exists to save the coach time, never to slow them down when they already know what they want.

---

## Hard rules

- **Read the state file before doing anything else.** Never re-run analysis that's still fresh - that wastes the coach's Apify/OpenAI/Gemini usage for nothing.
- **30-day cadence is the default, and it's always overridable on request.** The freshness check flags the recommendation, it never blocks a coach who explicitly wants to refresh sooner - honor "run it now" immediately, no second-guessing. If the coach ever asks to change the 30-day number itself, that's a one-line note to remember for this coach, not a system-wide change.
- **Don't ask permission to run the refresh chain when it's needed.** Narrate it, don't gate it - this skill exists so the coach doesn't have to make that call themselves.
- **Always end at a handoff**, either to `carousel-creator` or `reel-creator`. This skill never writes content itself.
- **No em dashes.**
