# AI-Powered SEO Content — One-Page SOP Cheat Sheet

> **Print this.** Pin it above your desk. Use it for every piece of content.
> Full playbook with sources, reasoning, and edge cases lives in [`research/playbook.md`](research/playbook.md).

---

## The Core Thesis

> **AI replaces the typing. It does not replace the thinking.**

Six non-negotiables:

1. Human + AI > Either Alone — never ship zero-human-touch content
2. E-E-A-T is the Great Filter — Experience is the new moat
3. Systems over tools — SOPs beat prompt hacks
4. Quality > Quantity — the 80/20 rule applies in reverse
5. GEO (Generative Engine Optimization) is part of the job now
6. The funnel is shifting — invest less in TOF definitions, more in MOF/BOF proof

---

## Pre-Flight (do once per site, then maintain)

- [ ] Named author with verifiable bio + `Person`/`Organization` schema on every page
- [ ] Current content process documented in 1 page (stages, owners, time per stage, bottlenecks)
- [ ] Top 50 existing pages pulled from GSC, optimized before any new AI content ships
- [ ] Measurement layer installed:
  - GSC (rankings, CTR) — weekly
  - GA4 (organic traffic, conversions) — weekly
  - GA4 referral segment for `chat.openai.com`, `perplexity.ai`, `gemini.google.com`, `copilot.microsoft.com` — monthly
  - AI Citation Log (10 buyer-intent prompts × ChatGPT + Perplexity + Google AI Overviews) — monthly
  - Brand mentions (Google Alerts + Mention.com) — weekly
- [ ] Prompt library created with the **RTCC** structure (Role, Task, Context, Constraints) — versioned and shared

---

## The 6-Stage Workflow

```
┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  �────────────┐
│ 1 Research │→ │ 2 Outline  │→ │ 3 Draft    │→ │ 4 Enhance  │→ │ 5 Optimize │→ │ 6 Publish  │
│ AI + Human │  │ AI + Human │  │ AI-led     │  │ HUMAN-led  │  │ AI + Human │  │ HUMAN-led  │
└────────────┘  └────────────┘  └────────────┘  └────────────┘  └────────────┘  └────────────┘
       └──── Gate 1 ────�              │       └───── Gate 3 ─────┘
                                       │
                                   Gate 2                                    Gate 4
```

### Stage 1 — Research (AI + Human)

**AI does:** keyword clustering, top-10 SERP analysis, gap list, SERP-feature detection
**Human does:** pick the angle, confirm business fit, approve opportunity
**Output:** 1-page content brief — keyword, intent, angle, author, goal
**Gate 1:** Is the angle defensible for *this* brand? No angle = no article.

### Stage 2 — Outline (AI + Human)

**AI does:** H2/H3 structure, word-count suggestions, flags `[HUMAN]` slots
**Human does:** approve/edit structure, add the `[HUMAN]` slots, confirm internal links
**Output:** Approved outline with `[HUMAN]` slots clearly marked
**Gate 2:** Are there ≥ 2 `[HUMAN]` slots? No slots = commodity piece = not worth writing.

### Stage 3 — Draft (AI-led)

**AI does:** generates draft using **prompt chaining** (one prompt per section, not one mega-prompt)
**Human does:** review for hallucinations, mark `[VERIFY]` and `[REWRITE]` flags, insert first-pass data
**Output:** Marked-up draft

### Stage 4 — Enhance (HUMAN-led)

**This is the stage that decides whether you rank or disappear.**

**Human does:** rewrite `[REWRITE]` sections in your own voice, insert original data, screenshots, customer quotes, experience
**AI does:** suggests enhancements, polishes transitions, flags weak claims
**Output:** Enhanced draft
**Gate 3 — Enhancement Ratio ≥ 30%:**

| Signal | Required |
|---|---|
| First-hand experience present (story, screenshot, data) | ✅ |
| Original data or proprietary insight | ✅ |
| Cited sources for all factual claims | ✅ |
| Author's distinct point of view (not consensus) | ✅ |
| At least 1 section a human clearly wrote, not AI | ✅ |

Enhancement Ratio = (human words + human data points + original media) ÷ (total words + total claims). Floor: **30%**. Below 20% = commodity. Below 10% = AI slop.

### Stage 5 — Optimize (AI + Human)

**AI does:** title/meta variants, schema JSON-LD, internal-link suggestions, TL;DR block
**Human does:** final title/meta approval, validate schema with Rich Results Test, confirm internal links
**Output:** Optimized piece ready to publish

**GEO checklist (apply here):**
- [ ] Each section leads with a direct, citation-ready answer (1–2 sentences, factually dense)
- [ ] FAQ schema for 3–5 long-tail questions
- [ ] Definition-style formatting for every key concept ("X is [definition]. It works by [mechanism].")
- [ ] Statistics with named sources and dates
- [ ] About-the-Author markup linking to entity (LinkedIn, ORCID, company bio)
- [ ] Article schema with author, datePublished, dateModified, publisher
- [ ] TL;DR block in 3–5 bullets at the end
- [ ] Same facts cross-published in 2 external properties the brand controls

### Stage 6 — Publish (HUMAN-led)

- [ ] Published with correct schema, author byline, date
- [ ] Submitted in GSC for indexing if high-priority
- [ ] Shared in 2–3 relevant communities
- [ ] Outreach to 2–3 people who might genuinely link to it
- [ ] Logged in tracking sheet: target keyword, author, publish date, funnel stage, intended conversion
**Gate 4:** Does this piece have a measurable goal? No goal = don't publish.

---

## Quality Gates — Quick Reference

| Gate | Question | What blocks publication |
|---|---|---|
| **1 — Brief** | Is this piece worth writing? | No named author, no defensible angle |
| **2 — Outline** | Is the structure unique? | Zero `[HUMAN]` slots |
| **3 — Enhancement** | Does it beat what AI can generate alone? | Enhancement Ratio < 30% |
| **4 — Goal** | How will we know if it worked? | No target keyword / funnel stage / conversion |

---

## Monthly Ritual (30 minutes)

- [ ] **Citation Log** — prompt 10 buyer-intent queries in ChatGPT + Perplexity + Google AI Overviews; log which URLs/brands are cited verbatim
- [ ] **Under-cited gap analysis** — pick top 3 buyer-intent queries where you are *not* cited; update or write the closing pieces using the GEO checklist
- [ ] **Enhancement Ratio review** — for your top 10 and bottom 10 pieces by performance, score the Enhancement Ratio; check the correlation
- [ ] **Brief Rejection Meeting** — 15 minutes, review the week's Stage 1 briefs, explicitly reject the ones without a defensible angle

---

## Scaling Rules

| Scale | Pieces/month | Approach | Hard rule |
|---|---|---|---|
| Solo | 1–10 | All 6 stages, one person | Never skip Stage 4 |
| Small team (3–5) | 10–50 | Stage owners per role | Stage 4 owned by a named expert, not "the team" |
| Mid team (5–15) | 50–150 | Specialization + quality gates | Weekly QA sample of 10% |
| Programmatic | 150+ | Templates + AI + per-page QA | Every page still has a `[HUMAN]` slot — no exceptions |

**Programmatic only when:** unique structured data per page (integrations, comparisons, locations) **AND** you can staff per-page human enhancement. Don't use programmatic on YMYL topics.

---

## Things To Avoid (the "Do Not" list)

- ❌ Publishing AI content with no human reviewer (Lily Ray, Gael Breton)
- ❌ Chasing the latest AI tool instead of building the system (Nathan Gotch, Ross Hudgens, Matt Wolfe)
- ❌ Trying to hide AI use with detection-bypass tools (Gael Breton — they don't work)
- ❌ Pure top-of-funnel definitions and glossaries — ChatGPT answers those in 2 sentences (Nathan Gotch, Kevin Indig)
- ❌ Mass-producing thin AI pages and calling it strategy (Julian Goldie's volume without Lily Ray's E-E-A-T)
- ❌ Skipping Stage 4 because "the AI draft was good" — the Enhancement Gap is where ranking is won or lost (Gael Breton)
- ❌ Treating GEO as a future project — it is part of the job now (Bernard Huang)

---

## One-Sentence Summary

> **Optimize what you have, name a real author, draft with chained prompts, rewrite the human parts in your own voice with real data and experience, ship with schema and a goal, and track whether AI engines are citing you — every piece, every month.**

---

*Derived from [`research/playbook.md`](research/playbook.md). Sources: Matt Diggity, Nathan Gotch, Julian Goldie, Lily Ray, Gael Breton, Ross Hudgens, Mark Webster, Matt Wolfe, Bernard Huang, Kevin Indig. See playbook for full citations, disagreement map, rejected ideas, original contributions, weaknesses, and non-recommendations.*
