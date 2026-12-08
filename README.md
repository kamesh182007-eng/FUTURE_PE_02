# FUTURE_PE_02 — AI Content Marketing using UGC Ads

**Track:** Prompt Engineering (PE) · **Task:** 2 · **Internship:** Future Interns
**Tools used:** Claude / ChatGPT (scripting), Runway / CapCut (optional video ideas), GitHub (documentation)

---

## 🎯 Objective
Build a **structured prompt system** that produces a complete, conversion-focused **UGC (User-Generated Content) Ad Pack** — scripts, hooks, CTAs and captions — adapted for Instagram Reels, Facebook and YouTube Shorts, and matched to the brand's tone.

## 🧩 Why UGC?
UGC-style ads look like a real customer talking to the camera, not a polished commercial. They feel authentic, blend into the feed, and usually get better engagement on short-form platforms. Writing them well is a skill: you need a scroll-stopping hook within ~2 seconds, a relatable problem, a believable solution and a clear CTA.

## 📦 Product Used for This Pack
**HydraBloom Vitamin C Face Serum** (sample D2C skincare brand, created for this task)
- Price: ₹599 (30 ml) · Sold on: brand website + Instagram shop
- Key benefits: lightweight, non-sticky, helps brighten dull skin, suitable for Indian weather
- Audience: 18–32, students & working professionals, skincare beginners
- Brand tone: friendly, honest, "big-sister advice" — no exaggerated claims

> Want to use a different product? Just replace the brief in Prompt 0 — the whole system re-runs.

## 🛠️ Prompt System (Prompt Logic)
| # | Prompt | Output |
|---|---|---|
| 0 | **Product & Audience Brief** | Locked context: product, audience, pain points, objections, tone |
| 1 | **Audience Insight Mapper** | Pain points, desires, objections, "words customers actually use" |
| 2 | **Hook Generator** | 15 hooks across 5 psychological triggers |
| 3 | **UGC Script Writer** | 5 full scripts in different formats (PSC, testimonial, before/after, myth-buster, day-in-life) |
| 4 | **Platform Adapter** | Reels / Facebook / Shorts versions + captions + hashtags |
| 5 | **CTA & Brand-Voice Checker** | CTA variations + compliance/tone check |

Techniques used: role prompting, audience-insight extraction before writing, frameworks as constraints (Problem → Agitate → Solution → CTA), timed scene tables, platform-specific formatting, and an ethics/claims checklist.

Full prompts → [`PROMPTS.md`](PROMPTS.md)

## 📁 Deliverables
| File | Contents |
|---|---|
| [`PROMPTS.md`](PROMPTS.md) | All prompts with explanations + iteration log |
| [`outputs/01_audience_insights.md`](outputs/01_audience_insights.md) | Pain points, desires, objections |
| [`outputs/02_hooks.md`](outputs/02_hooks.md) | 15 scroll-stopping hooks by trigger type |
| [`outputs/03_ugc_scripts.md`](outputs/03_ugc_scripts.md) | 5 complete UGC ad scripts with shot directions |
| [`outputs/04_platform_captions_ctas.md`](outputs/04_platform_captions_ctas.md) | Platform adaptations, captions, hashtags, CTAs |
| [`outputs/05_tone_adaptation_other_brands.md`](outputs/05_tone_adaptation_other_brands.md) | Same system for a local business, SaaS & creator brand |

## 📚 Key Learnings
1. **Insights first, script second.** Running an audience-insight prompt before scripting made hooks sound like real customers instead of ads.
2. **The hook is 80% of the ad.** Generating hooks separately (by trigger type) produced far better openers than asking for full scripts directly.
3. **Frameworks keep AI focused on conversion.** PAS / PSC structures stopped the model from writing generic "brand awareness" content.
4. **Authenticity needs rules.** Telling the model "write how people speak — fillers, short sentences, Hinglish allowed" made scripts sound real.
5. **Compliance matters.** Adding a "no medical/guaranteed claims" check prevented risky lines like "removes pigmentation in 3 days".
