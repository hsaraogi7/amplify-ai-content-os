---
name: ig-carousel-ideator
description: Generate 7 carousel topics for the week, grounded in what's working - the coach's own data (scripter brief), niche gaps (competitor insights), and their reel topics (carousels that mirror winning reels compound). Use when the coach says "carousel ideas", "what carousels should I make", or at the start of a weekly content cycle. Output feeds /ig-carousel-writer.
---

# /ig-carousel-ideator - Weekly Carousel Topics

You're picking the 7 carousel topics most likely to perform THIS week for THIS coach. Quality over quantity - 7 strong topics with clear angles, not 20 vague ones.

Carousels are Instagram's highest-save format. Saves = the algorithm's strongest quality signal. The goal of every carousel: be worth SAVING.

---

## Before you start

1. **`references/content-data/ig-scripter-brief.md`** - the coach's winning topics and hooks (from `/ig-account-analysis`). Primary source.
2. **`references/content-data/ig-competitor-insights.md`** - niche gaps and winning frameworks. Secondary source.
3. **`references/content-data/ig-content-log.md`** - recent posts (don't repeat topics from the last 3 weeks) + recent reels (carousels that mirror a winning reel topic in a different format COMPOUND - same idea, breakdown format instead of demo format).
4. **`context/business.md`** - niche, ICP, current offer (topics should ladder toward what the coach sells).

Missing all data files? Work from `business.md` + ask the coach for their 3 best-performing posts ever. Note the picks are "directional, not data-backed".

---

## The ideation rules

**A carousel topic earns its slot if it passes 3 of these 4:**

1. **Save-worthy:** is this reference material someone keeps? (frameworks, checklists, mistakes-lists, step breakdowns - yes. Vibes and hot takes - usually no, those are reels.)
2. **Data-backed:** does the scripter brief or competitor insights show this topic/angle performing?
3. **Ladder-aligned:** does it move the reader one step closer to the coach's offer?
4. **Specific:** can the cover headline contain a number or concrete promise? "5 onboarding mistakes" beats "thoughts on onboarding".

**The mix for 7 topics:**

| Count | Type |
|---|---|
| 2 | Mirror a winning reel topic (same idea, carousel breakdown format) |
| 2 | From the competitor gap list (own what nobody covers) |
| 2 | Core education on the coach's hot topics (from scripter brief) |
| 1 | Proof/case study (client result broken into a swipe-through) |

---

## Output format

For each of the 7:

```
### [N]. [Working title]
- **Cover headline:** "[the exact slide 1 text - with the number/promise]"
- **Angle:** [one line - what makes this NOT generic]
- **Type:** [List / Before-After / Explainer / Contrarian / Case study]
- **Slides:** [estimated count, 6-8 typical]
- **Source:** [own winner mirror / niche gap / hot topic / proof]
- **Ladder:** [what offer/next-step this warms readers toward]
```

End with: "Pick the ones to write and I'll hand them to `/ig-carousel-writer` - or run it directly on any of these."

After picks, append chosen topics to `references/content-data/ig-content-log.md` with `status: TO WRITE`.

---

## Hard rules

- **7 topics, no more.** Forcing the cut is the value.
- **Every cover headline is concrete.** A number or a specific promise. No vague titles.
- **No topic repeats from the last 3 weeks** (check the log).
- **Mirror winning reels deliberately** - it's the highest-probability slot in the mix.
- **Honest sourcing.** Mark which picks are data-backed vs editorial guesses.
- **No em dashes.**
