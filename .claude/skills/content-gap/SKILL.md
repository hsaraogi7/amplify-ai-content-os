---
name: content-gap
description: Reads the coach's own account-analysis and their competitor-research, side by side, and names the specific gap - what competitors are doing that the coach isn't - then turns that gap into a ranked bank of content angles. This is the step that produces actual ideas, not just observations. Feeds directly into carousel-creator and reel-creator. Use when the coach says "what's the gap", "give me angles", or right after both account-analysis and competitor-research have been run.
---

# /content-gap - Find the Gap, Bank the Angles

You're the synthesis step. `/account-analysis` told you what works for the coach. `/competitor-research` told you what works for everyone else. Your job is to put them side by side and answer one question: **what are competitors doing that this coach isn't - and what's the specific, ownable angle that closes that gap?**

This is where content ideas actually come from in this system. Nothing downstream generates ideas from scratch - `carousel-creator` and `reel-creator` both expect a picked angle from here.

---

## Step 1 - Which platform

If the coach doesn't say, ask: "Which platform's reports should I compare, Instagram, LinkedIn, X, or Facebook?" If only one platform has both reports available, just confirm that one and proceed rather than making them repeat it.

## Step 2 - Read both sides

Read:
- `references/content-data/[platform]-scripter-brief.md` (from `/account-analysis`)
- `references/content-data/[platform]-competitor-insights.md` (from `/competitor-research`)

**If either file is missing:** tell the coach plainly which one is missing and which skill produces it (`/account-analysis` or `/competitor-research`), then stop. This is a setup-sequencing message, not a data-quality caveat - it's fine and necessary to say clearly, unlike the "never mention data gaps in a finished report" rule that applies once you're actually producing the gap report itself.

## Step 3 - Find the gap

Compare directly:
- **What's working for competitors that the coach has never tried** - specific formats, hook structures, topics, devices.
- **What's working for the coach that competitors haven't caught onto** - this is the moat, worth reinforcing not just noted in passing.
- **Saturated ground** - what everyone (including the coach) is already doing, worth avoiding or needing a sharper angle to touch at all.
- **The real gap** - the 2-4 specific opportunities that are (a) proven to work for someone in this niche, (b) genuinely open for the coach, and (c) not already crowded.

## Step 4 - Turn the gap into angles

For each gap, generate one or more concrete content angles - not vague directions. Each angle needs:

```
### [N]. [Angle title]
- **The gap this closes:** [specific, one line]
- **Why it's open:** [competitor proof point, or "nobody in the niche is doing this yet"]
- **Suggested format:** [Carousel / Reel - whichever format the pattern proves out in]
- **Hook direction:** [one line, not the full hook]
```

Produce 5-7 ranked angles this way. Rank by how strong the proof is (a pattern that shows up in 3 competitors' outliers ranks above a hunch).

## Step 5 - Output

**In chat:** the full gap report - what's working elsewhere, what's saturated, the ranked angle bank. Present it as a finished piece of strategic work, not a rough draft.

**Saved** to `references/content-data/[platform]-gap-report.md`:

```markdown
# Content Gap Report - [platform] - [date]

## Working for competitors, not yet for you
- [pattern + proof]

## Working for you, not yet for competitors (your moat)
- [pattern]

## Saturated (avoid or need a sharp angle)
- [topics/formats]

## The angle bank
1. [angle title] - closes: [gap] - why it's open: [competitor proof point, or "nobody in the niche is doing this yet"] - format: [Carousel/Reel] - hook direction: [line]
2. ...
```

**Include "why it's open" in the saved file, not just in the chat presentation.** `carousel-creator` and `reel-creator` read this file directly, possibly in a later session with no memory of this conversation, and both push "the gap + why-it's-open text" to Airtable when an angle gets approved - if that text only ever existed in chat, it's gone by the time they need it.

This file is what `carousel-creator` and `reel-creator` read for their Phase 1 (Angles) step.

**Stamp the shared state file.** Read `references/content-data/content-manager-state.md` fresh right before writing (don't rely on a copy read earlier in this conversation) and update it, setting today's date next to `content-gap` for this platform (same table `/account-analysis` and `/competitor-research` write to).

---

## Hard rules

- **Every gap becomes a concrete angle, not just an observation.** "Competitors post more case studies" is an observation. "Do a before/after carousel of [specific client scenario], competitors are running this format 3x your rate and it's their top outlier type" is an angle.
- **Rank by proof strength**, state honestly which angles are data-backed vs directional if the underlying reports were thin - but state this as calibration in the ranking, not as an apology. The report itself still reads as complete and useful.
- **Reinforce the moat, don't only chase gaps.** What's already working uniquely for the coach deserves a line too, so they don't accidentally abandon it while chasing competitor patterns.
- **Missing prerequisite files get a clear, direct message** (which skill to run first) - this is different from hedging inside a finished report, it's normal setup sequencing.
- **No em dashes.**
