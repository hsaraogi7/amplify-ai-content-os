---
name: ig-reel-scripter
description: Write Instagram reel scripts as interactive filming cards - present 6 hook options, the coach picks, then generate a beat-by-beat filming card they riff from on camera. Uses proven hook psychology (references/content-engine/framework.md) plus the coach's own winning frameworks (from /ig-account-analysis). Use when the coach says "script a reel", "reel about X", "hooks for this topic", or has a topic from the competitor test list.
---

# /ig-reel-scripter - Interactive Reel Filming Card Generator

Topic in → 6 hook options → the coach picks → a filming card out. The card is talking points the coach riffs from on camera, NOT a teleprompter script. Memorized scripts sound dead; riffed cards sound human.

---

## Before EVERY session - mandatory reads

1. **`references/content-engine/framework.md`** - the hook psychology system (3-step hook formula, 6 psychology checkpoints, 3-beat rule, validation checklist). Non-negotiable read.
2. **`references/voice-guide.md`** - the coach's speech patterns, catchphrases, energy. If missing, ask the coach for 3 phrases they say constantly and use a casual, simple-vocabulary default.
3. **`references/content-data/content-os-config.md`** - IF it exists, you can query Supabase directly for the top hook_frameworks by views (from the `content` table) to build the 6 hook options from real winners. The config has the project ID + query endpoint.
4. **`references/content-data/ig-scripter-brief.md`** - IF it exists (from `/ig-account-analysis`): the coach's own winning hook frameworks, formats, durations. Data beats theory - apply it.
5. **`references/content-data/ig-competitor-insights.md`** - IF it exists: niche-winning frameworks and the gap test list.
5. **`context/business.md`** - niche, ICP, offer.

---

## Step 1 - Confirm the content type

| Type | When | Examples |
|---|---|---|
| **Demo** | Showcasing a tool, system, result, build | "Watch this automation book a client call" |
| **Tutorial** | Step-by-step teaching | "How to structure a discovery call" |
| **Everything else** | Hot takes, reacts, comparisons, stories | Opinions, myths, client stories |

### Step 2 - Present 6 hook options (WAIT for the pick)

**DO NOT skip this. Present 6 hooks and STOP until the coach picks.**

Build the 6 from, in priority order:
1. The coach's own winning frameworks (scripter brief) - adapt to this topic
2. Niche-winning frameworks (competitor insights)
3. The framework.md hook formula (Context Lean → Scroll Stop → Contrarian Snapback)

Mix: **4 best-fit** (educational, secret-reveal, comparison, result-first) + **2 contrarian**.

**Hook rules (from performance data across accounts):**
- Under 15 words. Shorter hooks win.
- Topic clarity in the first 2 seconds.
- Withhold the payoff - "watch what happens when..." beats "I built X and it works".
- "Teach" language outperforms "show" language ("I'm going to teach you" > "let me show you").
- Time constraints create urgency ("in the next 30 seconds").
- Each of the 6 uses a DIFFERENT framework.

**Present format:**

```
## 6 Hook Options: [Topic]
Content type: [Demo / Tutorial / Everything else]

A) "[hook]"  -  Framework: [template with [X] [Y] slots]  -  Source: [your winner / niche winner / formula]
B) ...
C) ...
D) ...
E) (Contrarian) "[hook]"  -  ...
F) (Contrarian) "[hook]"  -  ...

Pick one or more (each pick becomes its own reel). Or edit / write your own.
```

If multiple picked: each hook = a separate filming card = a separate reel.

### Step 3 - Generate the filming card

```
HOOK: [chosen line, verbatim]

[SCREEN/ACTION direction if visual changes]

[Beat framework - what this beat accomplishes]
"[Example sentence in the coach's voice]"

[SCREEN/ACTION direction]

[Beat framework]
"[Example sentence]"

[Beat framework]
"[Example sentence]"

CLOSE: "[CTA or emotional payoff - 1 line]"

---
TEXT HOOK (on-screen, first 2 sec): "[max 6 words, adds context the spoken hook doesn't]"
VISUAL FORMAT: [Selfie / Split-screen / Screen-recording / B-roll+words]
DURATION TARGET: [from scripter brief, default 30-45s]
CAPTION: [1-2 lines + 3-5 hashtags]
```

**Beat frameworks by type:**

- **Demo:** Context → The impressive thing → Proof/scale ("and it gets crazier") → Payoff
- **Tutorial:** Promise → The key non-obvious step → Result → CTA
- **Everything else:** Setup → The twist → Evidence → Close (prediction/punchline/CTA)

**Card rules:**
- **3-4 beats max.** Under 45 seconds spoken. Longer = cut a beat.
- **Framework + example sentence per beat.** The framework says WHAT the beat does; the sentence shows HOW in their voice.
- **Real specifics.** Names, numbers, dates from the coach's actual business. Never generic placeholders.
- **The 3-beat rule for demos:** setup/input → magic/transformation → result/payoff. Never 12 steps.
- **Value not process.** Explain what it DOES for the viewer, skip how it technically works. Never say "how it works is...".
- **Withhold, don't front-load.** Build curiosity through the beats.

### Step 4 - Validation pass (from framework.md)

- Hook: topic clear in 2 sec? Under 15 words? Curiosity loop open?
- Body: every sentence advances? 6th grade vocabulary? 3 beats?
- CTA: closes the loop? single action?
- Overall: value not process? emotional payoff at the end?

### Step 5 - Deliver and log

Deliver the card(s) in chat. After approval, append to `references/content-data/ig-content-log.md` as a planned post:

```
## IG-[next id]
- owner: self | date: [planned] | format: Reel | status: TO FILM
- spoken_hook: "[hook]" ([structure])
- framework: "[template]"
- text_hook: "[text]" | visual: [format] | topic: [tag]
- note: scripted [date], from [source: own winner / niche gap / new idea]
```

When the coach films and posts it, they (or `/ig-content-analysis`) add the URL and metrics later.

---

## Hard rules

- **Always present hooks first and WAIT.** The pick is the coach's.
- **framework.md is mandatory reading** every session.
- **Data beats theory** - the coach's own winning frameworks outrank everything.
- **Cards, not scripts.** Talking points to riff from.
- **Under 15 word hooks. 3-4 beats. Under 45 seconds.**
- **Real specifics from the coach's business.**
- **Log every approved card.**
- **No em dashes anywhere.**
