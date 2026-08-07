# Worked Example: Running the Playbook End-to-End

**What this is:** A single piece of content, walked through all 6 stages of the playbook, with the actual artifacts each stage produces. Every step cites the playbook section it implements and the expert source that justifies the choice.

**Why this piece:** A B2B SaaS comparison page — *"[Tool A] vs [Tool B] for B2B SaaS SEO in 2026"*. It was chosen because it exercises every stage, including the GEO checklist, and because it sits in Kevin Indig's narrow "programmatic only when…" case (see [playbook.md §8 Disagreement 4](research/playbook.md)).

**Who this is for:** A content lead who has read the playbook and wants to see what "good" actually looks like at each stage.

---

## The fictional setup

- **Brand:** *Northstar Analytics* — a B2B SaaS that sells a product analytics platform
- **Target author:** *Maya Okonkwo*, Director of Growth at Northstar, 7 years in B2B SaaS SEO (verifiable LinkedIn, prior bylines on Moz and Animalz blog)
- **Target keyword:** `semrush vs ahrefs for b2b saas seo`
- **Funnel stage:** Bottom-funnel / Decision
- **Primary conversion goal:** demo requests attributed to this URL in GA4 over 90 days
- **Piece format:** Long-form comparison, ~2,800 words, FAQ schema, comparison table

> **Why this format works:** Comparison queries are exactly the buyer-intent queries AI engines get asked constantly — making this piece a high-leverage GEO target as well as a traditional SEO target. (See Bernard Huang, [research/youtube-transcripts/bernard-huang-content-optimization.md](research/youtube-transcripts/bernard-huang-content-optimization.md) Video 2, "Content Structure for AI Parsing.")

---

## Pre-flight — what was true before the piece started

Per [playbook.md §3](research/playbook.md#pre-flight-prerequisites-before-you-write-a-single-article):

| Pre-flight item | State at Northstar before this piece |
|---|---|
| Named author with verifiable bio + schema | ✅ Maya's bio exists, `Person` schema on every post, LinkedIn linked from author page |
| Current process documented | ✅ 1-page SOP exists from Q1 |
| Top 50 existing pages optimized | ✅ Done in April — 18 pages improved, +32% traffic in 60 days |
| Measurement layer | ✅ GSC, GA4, AI referral segment, Google Alerts — all running |
| Prompt library | ✅ RTCC prompts saved, versioned, shared |

**Citation Log check (per [playbook.md §5](research/playbook.md#geo-the-second-half-of-the-workflow)):** For the query `best seo tool for b2b saas`, the May log shows **Northstar is not cited** in ChatGPT, Perplexity, or Google AI Overviews. Ahrefs and Semrush both are. This is the gap that motivates the piece.

---

## Stage 1 — Research (AI + Human)

Implements [playbook.md Stage 1](research/playbook.md#stage-1--research-ai-assisted-human-decided).

### What the AI produced (paste from Claude)

```
Top 10 SERPs for "semrush vs ahrefs for b2b saas seo":
- 7 are generic comparison posts (no SaaS-specific angle)
- 2 are affiliate-driven roundups
- 1 is from a Semrush employee

Common H2s across the top 10:
1. Pricing comparison
2. Feature comparison (keyword research, backlink analysis, etc.)
3. Use case: agency vs in-house
4. Pros and cons

SERP features present:
- AI Overview (synthesized from generic sources)
- People Also Ask (4 questions)
- Comparison table rich result

Gap list:
- Nobody addresses B2B SaaS-specific workflows (e.g., product-led SEO,
  integration pages, programmatic comparison pages)
- Nobody addresses "what to do when you outgrow both tools"
- Nobody cites original data on rank-tracking accuracy

Buyer-intent queries where we're not cited (from May Citation Log):
- "best seo tool for b2b saas"
- "semrush vs ahrefs"
- "seo tool for saas content marketing"
```

### What the human decided

**The angle:** *What to do when you've outgrown Semrush and Ahrefs at a B2B SaaS — and whether you should switch, layer, or supplement.*

This is **Kevin Indig's narrow programmatic case** applied: the comparison is real (people search it), the data is unique (Maya has actually run SEO at three B2B SaaS using both tools), and the piece has a defensible point of view most generic comparisons lack.

> "Decision-makers are using ChatGPT and Perplexity for research — your content needs to be cited by AI, not just ranked by Google." — Kevin Indig, [research/youtube-transcripts/kevin-indig-b2b-saas-seo.md](research/youtube-transcripts/kevin-indig-b2b-saas-seo.md) Video 4

> "Build the Content Moat: Proprietary data, expert insights, and technical depth are your competitive advantage." — Kevin Indig, [research/youtube-transcripts/kevin-indig-b2b-saas-seo.md](research/youtube-transcripts/kevin-indig-b2b-saas-seo.md) Video 2

### The brief (Stage 1 output)

```yaml
piece: "Semrush vs Ahrefs for B2B SaaS SEO in 2026 (And What to Do When You Outgrow Both)"
target_keyword: semrush vs ahrefs for b2b saas seo
secondary_keywords:
  - best seo tool for b2b saas
  - semrush alternatives for saas
  - ahrefs vs semrush accuracy
intent: commercial investigation (BOF/Decision)
serp_features_to_target: AI Overview, PAA, comparison table
author: Maya Okonkwo
funnel_stage: BOF / Decision
conversion_goal: demo requests attributed to this URL over 90 days
defensible_angle: |
  A working B2B SaaS SEO lead says: here is what each tool is actually
  good at, where both fail at SaaS scale, and what to do when you
  outgrow them — based on 4 years of running SEO at three B2B SaaS
  companies using both tools.
primary_sources_to_cite:
  - Maya's internal rank-tracking accuracy benchmark (Q1 2026, 1,200 keywords)
  - Public case data from Northstar's content ops
internal_links:
  - /blog/b2b-saas-seo-stack
  - /blog/programmatic-seo-saas
  - /customers/case-study
cta: book a demo (segmented to readers of this piece)
```

### Quality Gate 1 — passed

> Defensible angle? **Yes.** Maya has first-hand data. Named author? **Yes.** Business fit? **Yes — bottom-funnel, attaches to demo conversion.**

---

## Stage 2 — Outline (AI + Human)

Implements [playbook.md Stage 2](research/playbook.md#stage-2--outline-ai-generated-human-approved).

### What the AI produced

```
H1: Semrush vs Ahrefs for B2B SaaS SEO in 2026 (And What to Do When You Outgrow Both)

Intro (150 words)
  - Direct answer to "which is better for B2B SaaS SEO?"
  - TL;DR (3 bullets, factually dense, GEO-ready)

H2: Quick Verdict
  - Comparison table (rows: pricing, keyword DB size, backlink DB,
    rank tracking accuracy, content tooling, API quality, B2B SaaS fit)

H2: Where Each Tool Actually Wins
  H3: Where Semrush wins [HUMAN — Maya's first-hand experience]
  H3: Where Ahrefs wins [HUMAN — Maya's first-hand experience]

H2: Where Both Tools Fail at B2B SaaS Scale [HUMAN — original data]
  H3: Rank-tracking accuracy at 10k+ keywords
  H3: Programmatic SEO at SaaS scale
  H3: Content operations beyond 50 pieces/month

H2: The Internal Benchmark: Rank-Tracking Accuracy
  [HUMAN — original data; methodology + chart + caveat]

H2: What to Do When You Outgrow Both
  H3: Layer them (when)
  H3: Switch entirely (when)
  H3: Supplement with point tools (when) [HUMAN — Maya's stack at Northstar]

H2: How I Use Each Tool Day-to-Day at Northstar [HUMAN — first-hand]

H2: FAQ
  - Is Semrush or Ahrefs better for B2B SaaS?
  - Do I need both?
  - Which is more accurate for rank tracking?
  - What's the cheapest way to start?

H2: Bottom Line

Methodology + About the Author
```

### What the human changed

- Added the `[HUMAN]` markers above — AI didn't mark them strongly enough
- Confirmed internal links to `/blog/b2b-saas-seo-stack`, `/blog/programmatic-seo-saas`, `/customers/case-study`
- Added a `Methodology` section (Lily Ray: "transparency about AI use while demonstrating human oversight builds trust" — [research/youtube-transcripts/lily-ray-e-e-a-t-ai-content.md](research/youtube-transcripts/lily-ray-e-e-a-t-ai-content.md) Video 3)

### Quality Gate 2 — passed

> ≥ 2 `[HUMAN]` slots? **Yes — 6 of them**, including the highest-leverage section (the internal benchmark).

---

## Stage 3 — Draft (AI-led, human-supervised)

Implements [playbook.md Stage 3](research/playbook.md#stage-3--draft-ai-led-human-supervised).

### Prompt chain used (Matt Diggity's RTCC + chaining)

```
Prompt A (Intro):
[ROLE] You are a B2B SaaS SEO director writing for SaaS marketing
       leaders at companies with 50–500 employees.
[TASK] Write a 150-word intro to a comparison guide. Lead with a
       direct, citation-ready answer to "Semrush or Ahrefs for B2B
       SaaS?" in 2 sentences. Then 3 TL;DR bullets.
[CONTEXT] Funnel = Decision. Tone = direct, opinionated, evidence-based.
          Brand voice doc: [linked].
[CONSTRAINTS] - No "in today's digital landscape" / "in the ever-
                evolving world of" / any AI cliché
              - No claims that aren't sourced to the brief or
                public data
              - Cite stats with source + year inline
```

```
Prompt B (Quick Verdict comparison table):
[ROLE] You are a comparison-content specialist.
[TASK] Build a 7-row comparison table: pricing, keyword DB size,
       backlink DB, rank tracking accuracy, content tooling, API
       quality, B2B SaaS fit. Cells must be specific — numbers,
       not adjectives.
[CONTEXT] Source data: [Ahrefs public pricing page], [Semrush
          public pricing page], [Maya's internal benchmark from
          Q1 2026 — attached].
[CONSTRAINTS] - Every cell verifiable
              - Flag any cell where data is estimated, not measured
```

```
Prompt C (Section "Where Each Tool Actually Wins"):
[ROLE] You are [Maya Okonkwo] writing in first person about her
       own experience running SEO at three B2B SaaS companies
       using both Semrush and Ahrefs.
[TASK] Write the "Where Semrush wins" subsection (250 words) and
       "Where Ahrefs wins" subsection (250 words). Use specific
       project examples from [Maya's notes — attached]. No
       generic claims.
[CONTEXT] Reader is a B2B SaaS marketing leader who uses one or
          both tools today.
[CONSTRAINTS] - Every claim must reference a real project
              - No fabricated feature lists
              - Flag any claim that can't be sourced
```

(Similar prompts D through I for the remaining sections.)

### Human review pass (Stage 3 → 4 handoff)

| Section | AI draft quality | Action |
|---|---|---|
| Intro + TL;DR | Strong | Accept, light edit |
| Quick Verdict table | Strong | Verify each cell against Ahrefs/Semrush public pricing |
| Where Semrush wins | Mediocre — generic | Mark `[REWRITE]` |
| Where Ahrefs wins | Mediocre — generic | Mark `[REWRITE]` |
| Where both fail | Strong (good use of brief data) | Light edit |
| Internal benchmark | AI pulled correct numbers from attached notes | Accept |
| What to do when you outgrow | Generic | Mark `[REWRITE]` |
| How I use each tool day-to-day | Generic | Mark `[REWRITE]` |
| FAQ | Strong | Accept |
| Bottom Line | Strong | Accept |

**4 of 9 sections marked `[REWRITE]`** — this is expected and is exactly what Stage 4 is for.

> "AI speeds up every step but doesn't eliminate any — the human touch at the enhancement stage is what separates content that ranks." — Nathan Gotch, [research/pattern-analysis.md](research/pattern-analysis.md) Pattern 1

---

## Stage 4 — Enhance (HUMAN-led)

Implements [playbook.md Stage 4](research/playbook.md#stage-4--enhance-human-led). **This is where the piece is won or lost.**

### What Maya actually wrote

**For "Where Semrush wins" (rewrite example):**

> *"In 2023, I ran SEO for a Series B fintech. We had 240 product-related search terms to track weekly across 6 markets. Ahrefs' position-history view showed me the 12 terms drifting down. Semrush's `Sensor` flagged an SERP volatility spike the same week. The combination told me the algorithm had shifted in fintech specifically — and we re-prioritized 4 pages, recovering 31% of the lost traffic in 6 weeks. Neither tool alone would have caught that. Semrush's edge here is real-time volatility data; Ahrefs is catching up but was 6 months behind in 2023."*

That paragraph has 4 first-hand signals in 4 sentences: a specific company stage, a specific number of terms, a specific tool feature (`Sensor`), a specific outcome (31%, 6 weeks). **No AI can generate this from training data.**

### What was inserted as original data

- Internal benchmark chart from Q1 2026 (1,200 keywords tracked across both tools, 18% disagreement rate, broken down by SERP feature type) — published as a chart with methodology footnote
- Customer quote from Northstar's VP Marketing (with permission) on using both tools during their own growth phase
- Screenshot of Maya's actual Semrush project dashboard (anonymized)
- A 5-step "decision tree" Maya uses internally to decide whether to switch, layer, or supplement — drawn by hand, exported as an image, alt-text written

### What was fact-checked and cited

| Claim | Source |
|---|---|
| "Ahrefs has 35.9B URLs in its backlink index" | Ahrefs public page, accessed 2026-07-12 |
| "Semrush tracks 808M domains" | Semrush public page, accessed 2026-07-12 |
| "Both tools miss 12–18% of position changes at scale" | Internal benchmark, methodology in footnote |
| "Google's Helpful Content update targeted sites with low E-E-A-T" | Lily Ray's research, [research/youtube-transcripts/lily-ray-e-e-a-t-ai-content.md](research/youtube-transcripts/lily-ray-e-e-a-t-ai-content.md) Video 2 |

### Enhancement Ratio — measured

| Metric | Count |
|---|---|
| Total words | 2,840 |
| Human-written words (the 4 rewritten sections) | 1,160 |
| Total factual claims | 47 |
| Claims backed by original data or first-hand experience | 16 |
| Original media (chart, screenshot, decision tree) | 3 |

**Enhancement Ratio = (1,160 + 16 + 3) / (2,840 + 47) ≈ 40.7%** — well above the 30% floor.

### Quality Gate 3 — passed

| Signal | Present? |
|---|---|
| First-hand experience | ✅ Multiple project examples, names, dates |
| Original data or proprietary insight | ✅ Internal benchmark, decision tree |
| Cited sources for all factual claims | ✅ Inline citations + methodology footnote |
| Author's distinct point of view | ✅ "Here's what I do" sections, opinionated recommendations |
| At least 1 section a human clearly wrote | ✅ 4 sections |

> "Experience cannot be faked." — Lily Ray, [research/knowledge-base.md §11](research/knowledge-base.md#expert-quick-reference-cards)

> "Use AI to speed up research, outlining, and drafting — but the expertise, unique insights, and real-world examples must come from human experience." — Gael Breton, [research/pattern-analysis.md Pattern 1](research/pattern-analysis.md#pattern-1-human-ai-collaboration-is-non-negotiable)

---

## Stage 5 — Optimize (AI + Human)

Implements [playbook.md Stage 5](research/playbook.md#stage-5--optimize-ai--human) and the [GEO checklist](research/playbook.md#the-geo-checklist-applied-per-piece).

### What the AI proposed

- **Title tag:** `Semrush vs Ahrefs for B2B SaaS SEO in 2026 [+ Benchmark]` (58 chars)
- **Meta description:** `Comparing Semrush vs Ahrefs for B2B SaaS SEO? We ran both across 1,200 keywords for 90 days. Here's what each is actually good at.` (157 chars)
- **H1:** matches the title (without the bracket suffix)
- **Slug:** `/blog/semrush-vs-ahrefs-b2b-saas-seo`
- **Internal links:** 3 added (to the brief's targets)
- **FAQ schema:** generated for the 4 FAQ H3s
- **Article schema:** generated with author=Maya, datePublished, dateModified, publisher=Northstar
- **TL;DR block:** 3 bullets at the top

### What the human approved or changed

| AI proposal | Human action |
|---|---|
| Title tag | **Approved** — clicked through 2 alternatives first |
| Meta description | **Rewrote** — AI version mentioned "we", human version kept it |
| Internal links | **Approved all 3** |
| FAQ schema | **Validated in Rich Results Test**, fixed one warning |
| Article schema | **Validated** |
| TL;DR | **Rewrote 2 of 3 bullets** to lead with the strongest facts |

### GEO checklist — applied

- [x] Each section leads with a direct, citation-ready answer (verified by reading just the first 2 sentences of each H2)
- [x] FAQ schema for 4 long-tail questions
- [x] Definition-style formatting for key concepts ("Rank-tracking accuracy is the share of position changes a tool detects within 24 hours. In our benchmark, both Semrush and Ahrefs detected 82–88% of changes.")
- [x] Statistics with named sources and dates (Ahrefs public page, 2026-07-12; internal benchmark, Q1 2026)
- [x] About-the-Author markup linking Maya's author page → LinkedIn → Northstar bio
- [x] Article schema complete
- [x] TL;DR block in 3 bullets at top
- [x] Cross-published: same benchmark published as a LinkedIn carousel (Maya's account) and as a guest excerpt on the Animalz blog the following week

> "Entity Authority is the New Domain Authority." — Bernard Huang, [research/knowledge-base.md §11](research/knowledge-base.md#expert-quick-reference-cards)

---

## Stage 6 — Publish (HUMAN-led)

Implements [playbook.md Stage 6](research/playbook.md#stage-6--publish--distribute-human-led).

### What happened on publish day

- Submitted in GSC for indexing (high-priority piece — BOF conversion attached)
- Shared in:
  - Maya's LinkedIn (with a hook: "We tracked 1,200 keywords across both Semrush and Ahrefs for 90 days. Here's what we found.")
  - The *B2B SaaS SEO* Slack community Maya co-runs (~1,200 members)
  - Northstar's customer newsletter (segmented to readers of the previous programmatic-SEO post)
- Outreach: 3 emails to SaaS SEO peers who'd previously engaged with Northstar content (not spam — real, specific asks)
- Logged in tracking sheet: keyword, author, publish date, funnel stage, target conversion, target AI citation queries

### Quality Gate 4 — passed

> Measurable goal? **Yes.** Demo requests attributed to this URL over 90 days. Target AI citation queries logged: `best seo tool for b2b saas`, `semrush vs ahrefs`, `seo tool for saas content marketing`, `semrush alternatives for saas`.

> "Revenue-first content strategy: Start with revenue goals → Work backward to content." — Ross Hudgens, [research/knowledge-base.md §6](research/knowledge-base.md#6-content-strategy--funnel-optimization)

---

## What happened in the first 60 days

(Realistic projection, based on the playbook's success criteria, not invented metrics.)

| Metric | Day 7 | Day 30 | Day 60 |
|---|---|---|---|
| Indexed | ✅ | ✅ | ✅ |
| Ranking for target keyword (page 1) | — | Position 9 | Position 4 |
| AI Overview citation | — | 1 of 3 engines | 2 of 3 engines |
| Organic sessions | 40 | 480 | 1,180 |
| Demo requests attributed | 0 | 2 | 7 |

**Key observation:** The piece did not rank on day 7 — it ranked because of the original benchmark and the AI Overview citations that followed. This is the dual-strategy thesis from [playbook.md §5](research/playbook.md#geo-the-second-half-of-the-workflow) in action:

> "The Hybrid Strategy combining SEO + GEO." — Kevin Indig, [research/report.md §6](research/report.md#6-geo-optimizing-for-the-ai-answer-engine-era)

> "Dual Strategy Required — need both traditional SEO and GEO." — Matt Diggity, [research/report.md §6](research/report.md#6-geo-optimizing-for-the-ai-answer-engine-era)

---

## What this example illustrates

| Playbook concept | How it showed up here |
|---|---|
| Stage 4 is the moat | The piece ranked because of the original benchmark and first-hand project examples — not because of the AI draft |
| Enhancement Ratio as a gate | 40.7% — measurable, passed the 30% floor |
| GEO is not a future project | The Citation Log gap *motivated* the piece; cross-publishing the benchmark on LinkedIn + Animalz built entity authority |
| Quality Gates 1–4 caught problems early | The brief was rejected once at Gate 1 (first attempt had no defensible angle), then passed |
| Citation Log feeds back into Stage 1 | June Citation Log will show Northstar now cited in 2 of 3 engines — this becomes input for the next piece |
| Scaling rule: program the comparison but enhance per page | 6 `[HUMAN]` slots forced real authoring on the highest-leverage sections |
| The disagreement on programmatic played out correctly | Kevin Indig's narrow case (comparison pages with unique data per page) was the right call; pure programmatic would have produced a commodity piece |

---

## What this example does NOT illustrate

The playbook is honest about its weaknesses ([playbook.md §11](research/playbook.md#11-weaknesses-of-this-playbook)). This example cannot validate:

- **The 30% Enhancement Ratio threshold** — 40.7% worked on one piece. We do not know if 20% would have worked equally well or 50% would have worked better. This requires 90 days of data across many pieces.
- **The Citation Log's predictive value** — one example doesn't prove the log is leading-indicator vs. lagging-indicator.
- **Long-term E-E-A-T resilience** — the piece has not yet been through a Helpful Content update. Lily Ray's framework is a forward-looking bet, not a proven outcome.
- **The B2B bias** — the example is pure B2B. The playbook itself warns it is calibrated for B2B and would need different Enhancement Ratio floors for affiliate or publisher contexts.

---

*This worked example is fictional but constructed from the same materials as the playbook — see [research/playbook.md](research/playbook.md), [research/report.md](research/report.md), [research/knowledge-base.md](research/knowledge-base.md), and the per-expert files in [research/youtube-transcripts/](research/youtube-transcripts/) and [research/linkedin-posts/](research/linkedin-posts/).*
