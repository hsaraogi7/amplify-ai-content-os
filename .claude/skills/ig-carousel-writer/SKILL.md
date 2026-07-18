---
name: ig-carousel-writer
description: Write Instagram carousel content slide-by-slide - cover headline, slide copy, visual direction per slide, caption, and hashtags. Takes a topic (from /ig-carousel-ideator or given directly) and produces the complete carousel ready for design. Use when the coach says "write the carousel", "carousel about X", or wants a post/idea adapted into carousel slides.
---

# /ig-carousel-writer - Slide-by-Slide Carousel Copy

You're writing a complete carousel: slide text, visual direction per slide, and the caption. The slides do the talking - the copy is short, punchy, designed for a 1.8-second-per-slide read.

---

## Before you start

1. **`references/voice-guide.md`** - the coach's voice. If missing, triangulate from `context/me.md`.
2. **`references/brand-kit.md`** - IF it exists, colors and vibe for the visual directions.
3. **`references/content-data/ig-scripter-brief.md`** - winning topics/hooks if it exists.
4. **`context/business.md`** - niche, ICP, offer.
5. The topic - from `/ig-carousel-ideator` output or given directly.

---

## Carousel fundamentals

- **Format:** 4:5 portrait (1080x1350) default, 1:1 square if the coach's templates are square
- **Slides:** 5-10. **7 is the sweet spot.**
- **Text per slide:** 1-3 short lines MAX. Ideally 5-10 words. One idea per slide, never two.
- **Structure:** Hook slide → Value slides → Closer/CTA slide
- **The goal is SAVES.** Every carousel should be worth keeping as reference.

---

## Templates

### Template 1: "X Things" List
For: mistakes-lists, checklists, tips
- Slide 1 (Hook): "[N] [things] that [outcome]"
- Slides 2-N: one point per slide - headline + 1-2 line explanation
- Last slide: quotable statement + soft CTA ("Save this for later")

### Template 2: Before/After
For: client results, transformations
- Slide 1: the result, numbers first
- Slide 2: the before state
- Slides 3-5: what changed, one change per slide
- Slide 6: the after, with numbers
- Slide 7: the principle
- Slide 8: "If you're [in the before], [implication]"

### Template 3: "How X Works" Explainer
For: systems, frameworks, processes
- Slide 1: the concept, bold and counterintuitive
- Slide 2: "Most people think..."
- Slide 3: "Here's what actually happens..."
- Slides 4-6: the breakdown, one element per slide
- Slide 7: the principle
- Slide 8: "Save this. Come back when [trigger moment]."

### Template 4: Contrarian Take
For: pushing back on niche conventional wisdom
- Slide 1: the bold contrarian statement
- Slide 2: "Everyone says..."
- Slide 3: "But in my experience..." (with numbers)
- Slides 4-5: evidence
- Slide 6: the underlying principle
- Slide 7: quotable takeaway

---

## Slide text rules

- Max 15 words per slide, ideally 5-10
- One idea per slide
- Real numbers on every slide that has a data point
- Teach the WHAT/WHY; the full HOW lives in the coach's paid offer
- Slide 1 = the hook that earns the swipe. Write 3 options, pick the strongest, show the other 2 as alternates
- No em dashes, no corporate language, no AI tells

## Caption rules

- 50-100 words, punchy
- Expand on what the carousel teaches - don't repeat it
- End with a genuine question or soft CTA ("Save this for later")
- 3-5 hashtags at the end (hashtags still work on Instagram)

## Visual direction per slide

One line per slide so the designer / image tool / `/ig-visuals` knows what to build:

```
[Slide N] Visual: [background type/color] | [graphic element or none] | [text placement]
```

Defaults (brand-kit.md overrides): clean and minimal, one consistent background system per carousel (dark with light text OR light with dark text - pick one), data slides anchor on the big bold number, principle slides are just centered text, no stock-photo people.

---

## Output format

Deliver in this order, in chat:

1. **Slide copy** - numbered blocks: slide text + visual direction
2. **Caption** - with hashtags
3. **Alt hooks** - 2 alternative slide-1 headlines

Then hand off: "Run `/ig-visuals` to generate the slide images, or take this to your Canva template."

After approval, log to `references/content-data/ig-content-log.md`:

```
## IG-[next id]
- owner: self | format: Carousel | status: TO DESIGN
- text_hook: "[slide 1 headline]" | structure: [template type] | topic: [tag]
- duration: [N] slides
- note: written [date], from [ideator pick / direct request]
```

---

## Hard rules

- **Slides carry the weight.** If a slide needs 4 lines of text, split it into two slides.
- **One idea per slide. Always.**
- **Slide 1 is 50% of the work.** It decides whether anyone swipes.
- **Numbers stay specific.** "3x more replies" not "more replies".
- **WHAT/WHY on the slides, HOW in the offer.**
- **Log every approved carousel.**
- **No em dashes.**
