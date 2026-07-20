---
name: carousel-creator
description: The full carousel production line, three phases in one skill. Phase 1 (Angles) reads the content-gap report and presents carousel-ready angles for approval. Phase 2 (Script) writes slide-by-slide copy for approved angles and tracks them in Airtable. Phase 3 (Design) builds each slide as HTML in the coach's brand kit and renders it with headless Chrome, no image-generation key required (Gemini/nano banana is an optional background-art enhancement only). Use when the coach says "create a carousel", "carousel-creator", or after content-gap has produced an angle bank.
---

# /carousel-creator - Angles, Script, Design - One Skill, Three Phases

This skill runs in three phases across a conversation, not one shot. Don't skip ahead - each phase ends with the coach telling you to move to the next one.

```
Phase 1: ANGLES   -> coach says "the angles are good"      -> push to Airtable
Phase 2: SCRIPT    -> coach says "script these"              -> write slides, update Airtable
Phase 3: DESIGN     -> coach says "design [carousel]"          -> generate visuals, update Airtable
```

---

## Before Phase 1 - check the keys you'll need later

Check `references/content-data/content-os-config.md` exists and `AIRTABLE_API_KEY` and `AIRTABLE_CONTENT_BASE_ID` are in `.env` - these are required, Phase 2 pushes to Airtable and can't work without them. If missing, tell the coach which one and point to `/content-os-setup`, then stop - don't start Phase 1 only to get stuck at Phase 2.

`GEMINI_API_KEY` is NOT required - Phase 3's default design method is HTML + Chrome, no image-generation key needed. Only mention Gemini if the coach specifically wants the optional AI-background enhancement in Phase 3 and doesn't already have it configured.

---

## PHASE 1 - Angles

Read `references/content-data/[platform]-gap-report.md` (ask which platform if not obvious, or if the coach hasn't run `/content-gap` yet, tell them to run it first and stop).

Pull every angle tagged **Carousel** from the angle bank (and any Reel-tagged angle the coach specifically wants adapted - carousels can work for most angles, just ask if they want one shown that wasn't tagged for this format).

Present them:

```
## Carousel angles ready to build

1. [angle title] - closes: [gap] - hook direction: [line]
2. ...
```

**Wait for approval.** The coach says something like "the angles are good," or picks specific ones, or asks for tweaks - handle any of those, but do not proceed to Phase 2 until they've confirmed which angles to move forward with.

**The moment they approve:** push each approved angle to Airtable as a new row - `Title` = angle title, `Status` = "Angle Approved," `Platform` = the platform **in Title Case** (Instagram / LinkedIn / X / Facebook - Airtable's field uses this exact casing, not the lowercase form Supabase uses), `Format` = "Carousel," `Angle` = the "closes" text AND the "why it's open" text from the gap report, both included, `Source` = "Gap report," `Date Created` = today. Confirm to the coach: "Pushed [N] angles to your Content Pipeline. Say 'script these' whenever you're ready and I'll write the slides."

**Define `[slug]` here, once, and reuse it through all three phases for this piece:** a short lowercase-hyphenated version of the angle title (e.g. "3 Mistakes Killing Your Launch" → `3-mistakes-killing-your-launch`). Use the same slug in the Phase 3 file paths so a coach working on multiple carousels doesn't get their files mixed up.

---

## PHASE 2 - Script

Triggered when the coach says "script these" (or names specific ones). Before writing, read `references/content-data/[platform]-scripter-brief.md` if it exists (from `/account-analysis`) - the coach's own winning hook frameworks and topics. Data beats theory: if the brief shows a framework that's already working for this coach, prefer it over inventing a new one from the template alone.

For each approved angle, pick the right template based on the angle:

**"X Things" List** (mistakes-lists, checklists, tips): Slide 1 hook = "[N] [things] that [outcome]," slides 2-N one point per slide, last slide a quotable close.

**Before/After** (client results, transformations): Slide 1 the result with numbers, slide 2 the before state, 3-5 what changed, slide 6 the after, slide 7 the principle.

**How X Works Explainer** (systems, frameworks): Slide 1 the bold counterintuitive concept, 2-3 the myth vs reality setup, 4-6 the breakdown, 7 the principle.

**Contrarian Take** (pushing back on niche conventional wisdom): Slide 1 the bold statement, 2 "everyone says," 3 "but in my experience" with numbers, 4-5 evidence, 6 the principle.

Rules for every slide: max 15 words, ideally 5-10, one idea per slide, real numbers wherever there's a data point, 5-10 slides total (7 is the sweet spot).

Also write: the caption (50-100 words, ends with a genuine question or soft CTA, 3-5 hashtags), and 2 alternate slide-1 hooks.

**Deliver in chat**, then **update the Airtable row**: `Status` = "Scripted," `Script` = the full slide-by-slide copy, `Hook` = the chosen slide-1 hook. Tell the coach: "Scripted and saved to your pipeline. Say 'design [name]' when you want the actual visuals."

---

## PHASE 3 - Design

Triggered when the coach says "design" something. If they don't specify which carousel, check Airtable for Scripted-status rows: if there's exactly one, confirm that's the one; if more than one, ask which; **if there are none yet, tell the coach plainly they need to script something first ("nothing's scripted yet - say 'script these' on an approved angle first, then come back to design it") and stop, don't guess.**

Read `references/brand-kit.md` if it exists (colors, fonts, logo, vibe). If it doesn't exist, don't ask for one and don't stop - use this exact default and proceed: dark background, one accent color, generous white space, sans-serif headline weight.

**Default method: build each slide as HTML, then screenshot it with headless Chrome.** This is the primary path and works for every coach out of the box - no image-generation key required, and text always renders exactly right because it's real text, not AI-guessed pixels.

1. For each slide, write a self-contained HTML file at the native carousel dimension (1080x1350 for 4:5, the standard) - the slide's exact script text placed with CSS, styled to the brand kit's colors and fonts (or the clean default if no brand kit exists). One consistent visual system across the whole carousel: dark background with light text, OR light background with dark text - never mix within one carousel.
2. Render it: find a Chrome/Chromium binary on the coach's machine (Mac: typically `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`. Windows: typically `C:\Program Files\Google\Chrome\Application\chrome.exe`. Linux: `google-chrome` or `chromium` on PATH). Run headless with a screenshot flag at the exact target size, e.g. `"<chrome path>" --headless --disable-gpu --window-size=1080,1350 --screenshot="temp/carousels/[slug]/slide-01.png" "file:///<absolute path to slide-01.html>"`.
3. If no Chrome/Chromium is found anywhere on the machine, tell the coach plainly: "I need Chrome installed to render your slides precisely - it's free at google.com/chrome. Install it and say 'try again' whenever you're ready." Don't fall back to a lower-quality method silently.

**Optional enhancement, only if it's already set up:** if the coach has a Gemini/nano-banana image generation skill or key already configured, you can generate an AI visual (a painted background, an atmospheric scene, a photo-style element) and embed it as the HTML slide's background image before rendering - this is purely for richer visual texture, never for rendering the actual text. If nano-banana isn't set up, skip this entirely and just use clean HTML/CSS (solid color, gradient, or simple geometric background) - that is a completely acceptable finished result, not a fallback to apologize for.

Data slides anchor on the big bold number, principle slides stay minimal and centered, no stock-photo people.

After rendering, look at each PNG and confirm the text is sharp and matches the script exactly - HTML rendering should never garble text, but confirm the layout didn't overflow or clip before calling it done.

Save the finished slides to `temp/carousels/[slug]/slide-01.png` through `slide-0N.png`.

**Update Airtable:** `Status` = "Designed," `Platform` = still the same Title Case value from Phase 1 (don't re-derive it), `Design Notes` = the visual system used (colors, style, whether an AI background was used), and attach the generated files to `Design Asset` if the Airtable connection supports direct upload - otherwise tell the coach the local file path and let them drag the images in themselves.

Tell the coach: "Designed and saved. [N] slides in `temp/carousels/[slug]/`, and your pipeline is updated. Ready to post whenever you are."

---

## Hard rules

- **Three phases, in order, gated by the coach's word.** Never jump from angles straight to design.
- **Push to Airtable the moment angles are approved** - don't wait until scripting is done to create the pipeline record.
- **Update the same Airtable row through its lifecycle** (Angle Approved -> Scripted -> Designed), never create duplicate rows for the same piece.
- **One visual idea per slide. Always.** If a slide needs more than a couple lines, split it.
- **Slide 1 carries the weight** - it decides whether anyone swipes.
- **No brand kit is not a blocker.** Use a clean default and keep moving.
- **HTML + Chrome is the default design method, not a fallback.** It needs no image-generation key and never garbles text - that's the point. Gemini/nano-banana is an optional visual-texture enhancement only, used solely for background art, never for rendering the actual words.
- **Confirm every rendered slide before calling it done** - text should already be sharp since it's real HTML, but check for layout overflow or clipping.
- **No em dashes.**
