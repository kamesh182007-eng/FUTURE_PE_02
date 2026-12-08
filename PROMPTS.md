# Prompt System — UGC Ad Content Pack

Run prompts **in order, in one chat**.

---

## Prompt 0 — Product & Audience Brief
```
You are a performance marketer and UGC scriptwriter who has written hundreds of short-form
ads for Indian D2C brands. Store this brief. Reply only with "Brief locked" and a 2-line summary.

PRODUCT BRIEF
- Product name & type:
- Price & where to buy:
- Key benefits (only real, provable ones):
- Target audience (age, lifestyle, platform habits):
- Main problem it solves:
- Brand tone:
- Claims we must NOT make:
- Main conversion goal: [buy / visit site / DM / install]
```

## Prompt 1 — Audience Insight Mapper
**Why:** Great ads use the customer's own words. Extracting insights first stops the model from writing generic copy.
```
Before writing any ads, analyse the target audience. Output:
1. Top 5 pain points (in the customer's own words, informal)
2. Top 5 desires / dream outcomes
3. Top 5 objections / reasons they don't buy
4. 10 phrases real customers would say in a review or comment
5. 3 customer personas (name, age, 1-line situation)
```

## Prompt 2 — Hook Generator
**Why:** Viewers decide to scroll or stay in ~2 seconds. Separating hooks by psychological trigger gives variety for A/B testing.
```
Write 15 UGC ad hooks — 3 for each trigger:
1. Curiosity  2. Relatable pain  3. Bold/contrarian  4. Social proof  5. Result/transformation

Rules:
- Max 12 words, spoken out loud in under 3 seconds
- Sound like a real person talking to a phone camera, not a brand
- Hinglish is allowed if natural
- Also give a matching on-screen text overlay (max 6 words) for each hook
- No false or exaggerated claims
Output as a table: # | Trigger | Spoken hook | On-screen text
```

## Prompt 3 — UGC Script Writer
**Why:** Different formats work for different audiences and stages of awareness. Timed scene tables make scripts directly shootable.
```
Write 5 UGC ad scripts (25–40 seconds each) in these formats:
A) Problem → Solution → CTA
B) Honest testimonial / review
C) Before vs After routine (no fake results — show routine & feel)
D) Myth-buster
E) Day-in-my-life / GRWM (get ready with me)

For each script give:
- Title, format, target persona, best hook (from Prompt 2)
- A table: Time | Visual / Shot direction | Voiceover / Dialogue | On-screen text
- CTA line
- Creator notes (setting, energy, props)

Rules: conversational, short sentences, natural fillers ("honestly", "okay so"),
mention price or offer once, one clear CTA, follow the "claims we must NOT make" list.
```

## Prompt 4 — Platform Adapter
**Why:** The same ad performs differently per platform; length, captions and CTA placement must change.
```
Adapt the ad pack for 3 platforms: Instagram Reels, Facebook Feed/Reels, YouTube Shorts.
For each platform give:
- Ideal length & format tips
- 2 captions (one short, one story-style) with emojis used sparingly
- 10–15 relevant hashtags (mix of broad and niche)
- Where/how to place the CTA (sticker, link in bio, pinned comment, button)
```

## Prompt 5 — CTA Variations & Brand-Voice Check
```
1. Write 8 CTA variations: soft (2), direct (2), offer-based (2), urgency without fake scarcity (2).
2. Review all scripts against this checklist and list any fixes:
   - Hook in first 2 seconds? - One clear CTA? - Sounds human? - Matches brand tone?
   - Any medical, guaranteed or exaggerated claim? - Price/offer mentioned once?
```

## Prompt 6 — Brand-Type Tone Adapter
```
Using the same frameworks, write 1 hook + 1 short script (20–30 sec) + 1 caption for each:
a local business, a SaaS product, and a creator brand. Use the brief I provide for each.
Then give 3 lines explaining how tone changed per brand type.
```

---

## Iteration Log
| Version | Issue | Fix |
|---|---|---|
| v1 "Write an Instagram ad for my serum" | Sounded like a TV commercial; claimed "removes dark spots in 7 days" | Added UGC role + banned-claims list |
| v2 | Hooks were weak ("Hey guys, today I'll talk about…") | Separate hook prompt with triggers & 3-sec rule |
| v3 | Scripts hard to shoot | Added timed scene table with shot directions |
| v4 (final) | Platform captions generic | Added platform adapter + checklist review |
