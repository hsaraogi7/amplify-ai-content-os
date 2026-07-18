---
name: content-sprint
description: The live-workshop orchestrator - one command that takes a coach from "no ideas" to a content bank of scripted, ready-to-film reels/carousels in about 60-90 minutes, with zero paid tools beyond what's already set up. Chains a quick inspiration sweep into a ranked angle bank, then hands off into /ig-reel-scripter and /ig-carousel-writer for the actual filming/slide cards. Use when the coach says "run the content sprint", "give me today's ideas", "start the sprint", or at the start of a live content workshop block.
---

# /content-sprint - The Live Workshop Content Sprint

One command, four phases, one output: a content bank of scripted pieces the coach can film today. Built for a room, not a desk - no Apify signup, no billing, no waiting. Everything runs on the account the coach already has (Claude) plus their own memory and, if it's turned on, plain web search.

**The deal you're making with the coach:** in 60-90 minutes they walk out with 2-3 fully scripted pieces (reel filming cards and/or carousel slide decks), not just a list of ideas. Ideas without scripts don't get filmed. Protect the time for scripting - Phase 1 and 2 combined should not eat more than half the clock.

---

## Before you start

1. **`context/business.md`** - if this is empty or still has placeholder brackets, stop and run `/my-business` first (or, if there's genuinely no time, ask 3 quick questions instead: niche, ideal client, current #1 priority - and note the brief is "lite" because of it).
2. **`references/content-data/ig-scripter-brief.md`** and **`references/content-data/ig-competitor-insights.md`** - check if these exist. First-timers at a live event almost never have these yet (they need 10+ logged posts, which takes weeks). If missing, say so plainly and move on - Phase 1 below is designed to work with zero prior data.
3. Tell the coach the shape up front: *"Four phases, about 60-90 minutes. We're not researching for an hour - we're finding a few sparks, turning them into angles, and scripting the best ones so you leave with something to film today."*

---

## PHASE 1 - Quick Inspiration Sweep (10-15 min)

Goal: 3-5 real patterns of what's working right now in the coach's niche. Not exhaustive research - just enough sparks to react to. Two paths, pick based on what's available:

**Path A - the assistant can search the web:** search for what's getting engagement in the coach's niche right now (e.g. "[niche] instagram reel hooks 2026", "[niche] coach viral post"). Pull 3-5 concrete examples: what the hook says, what format it uses (reel/carousel/story), why it likely works. Cite what you found, don't invent examples.

**Path B - no web search available (default assumption in a room with mixed devices/tools):** ask the coach directly - *"Name 3-5 accounts in your niche you already follow and rate. For each one, what's ONE post or reel that actually stopped your scroll? What did they say in the first 3 seconds? What was on screen?"* This is exactly `/ig-competitor-research`'s manual-paste method, compressed to fit the room. It works with zero setup and is often more accurate than a cold search, since the coach already has good taste in their own niche.

Either path, close Phase 1 with a short pattern list in chat:

```
## What's working right now (3-5 patterns)
1. [pattern] - seen in: [example] - why it works: [one line]
2. ...
```

Do not spend more than 15 minutes here. If the coach is stuck picking accounts, move to Phase 2 with whatever was found - even 1-2 patterns is enough to react to.

---

## PHASE 2 - The Angle Bank (10-15 min)

This is context extraction, not a survey. Ask ONE question at a time, wait for the answer, don't let vague answers through.

1. **"What's the one thing your ideal client is struggling with THIS week?"** - push for specifics, not "getting more clients" but the actual moment ("staring at a blank content calendar on Sunday night").
2. **"Tell me one real thing that happened in your business this week"** - a client win, a mistake, a conversation, a number that moved. This becomes proof-based content, which always outperforms generic advice.
3. **"What's one thing people in your niche believe that you think is wrong?"** - this becomes the contrarian angle.

Skip any question already answered clearly in `context/business.md` or `references/voice-guide.md`.

Then generate **5-7 ranked content ideas**, each one borrowing or deliberately breaking a pattern from Phase 1:

```
## Content Bank - Angles

1. [Working title]
   Angle: [why THIS take, specific to them - not generic advice]
   Format: [Reel / Carousel / Static]
   Borrows from: [which Phase 1 pattern, or "new - from this week's story"]
   Hook direction: [one line, not the full hook yet]

2. ...
```

**Anti-generic guardrails - reject and rewrite any idea that is:**
- A bare listicle with no story or proof behind it ("5 tips for X")
- Framed as "let me show you" instead of a real stake or result
- Missing a specific number, name, or moment - "helped a client" is not specific, "helped Priya go from 3 to 11 discovery calls in a month" is
- Fake urgency or scarcity language
- Something any coach in any niche could have posted

If an idea fails these, either sharpen it with a follow-up question or cut it. 5 sharp ideas beat 7 generic ones.

**Hand the bank to the coach and have them pick 2-3** to actually script. More than 3 will not fit the remaining time.

---

## PHASE 3 - Pick and Script (remaining time, aim for 30-40 min)

For each idea the coach picked:

- **If Reel:** run `/ig-reel-scripter` on it. If time is tight, say so and offer: *"Full mode - I give you 6 hooks and you pick (a few minutes longer), or fast mode - I pick the strongest hook myself and go straight to the filming card?"* Let the coach choose. Either way it still produces a real filming card, never skip straight to a vague description.
- **If Carousel:** run `/ig-carousel-ideator` only if the coach wants more than one carousel option; otherwise go straight to `/ig-carousel-writer` on the picked idea.

Work through the coach's picks one at a time, fully, before moving to the next - a half-finished script is not a script.

---

## PHASE 4 - The Content Bank (5 min)

Close by writing `references/content-data/content-bank-[date].md`:

```markdown
# Content Bank - [date]

## What's working right now
[Phase 1 pattern list]

## Scripted today
1. [title] - [Reel/Carousel] - status: SCRIPTED, not yet filmed
   [link or note pointing to the filming card / slide deck above]
2. ...

## Ideas in the bank, not yet scripted
- [any Phase 2 ideas not picked - so nothing gets lost]
```

Tell the coach clearly what "done" looks like from here: **film it, post it, come back and log it** (via `/ig-content-analysis` once that's set up, or just note it in this file for now). A script that never gets filmed doesn't count for anything - say that plainly.

---

## Running this with a small group (e.g. a table of 4-5 people)

Each person's AI assistant only knows THEIR business (from their own `context/business.md`), so this always runs per-person, not once for the table. What the group CAN share:
- Phase 1 inspiration sweep - split up which accounts/niches each person searches, then trade notes. Faster than everyone searching the same thing.
- Accountability on the clock - agree on phase end-times out loud so nobody's assistant runs long on research and starves the scripting phase.

---

## Hard rules

- **Scripts, not just ideas.** The sprint is not done until at least 2 pieces are fully scripted, filming-card or slide-deck ready.
- **One question at a time in Phase 2.** Never dump multiple questions in one message.
- **No invented examples in Phase 1.** If web search isn't available and the coach can't name accounts, say the sweep is thin and move on - don't fabricate competitor posts.
- **Anti-generic guardrails are non-negotiable.** A generic idea wastes the coach's one shot at a scripted piece today.
- **Protect scripting time.** Phase 1 + 2 together should not exceed half of whatever time block this is running in.
- **No em dashes anywhere.**
