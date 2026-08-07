# The AI-Powered SEO Content Production Playbook / SOP

**A practical, opinionated Standard Operating Procedure for producing AI-assisted SEO content that ranks, gets cited, and builds durable authority.**

**Author:** Synthesis of research from 10 SEO/AI experts (Matt Diggity, Nathan Gotch, Julian Goldie, Lily Ray, Gael Breton, Ross Hudgens, Mark Webster, Matt Wolfe, Bernard Huang, Kevin Indig)

**Source research period:** June 2026

**Audience:** B2B SaaS content teams, growth marketers, and SEO leads who want a defensible workflow — not a hack.

---

## Table of Contents

1. [How to use this playbook](#how-to-use-this-playbook)
2. [Core thesis & guiding principles](#core-thesis--guiding-principles)
3. [Pre-flight: prerequisites before you write a single article](#pre-flight-prerequisites-before-you-write-a-single-article)
4. [The 6-Stage SOP (end-to-end)](#the-6-stage-sop-end-to-end)
5. [GEO: the second half of the workflow](#geo-the-second-half-of-the-workflow)
6. [Quality gates & the enhancement ratio](#quality-gates--the-enhancement-ratio)
7. [Scaling rules](#scaling-rules)
8. [Where experts disagree](#where-experts-disagree)
9. [What I rejected and why](#what-i-rejected-and-why)
10. [My original ideas](#my-original-ideas)
11. [Weaknesses of this playbook](#weaknesses-of-this-playbook)
12. [Who I would NOT recommend following and why](#who-i-would-not-recommend-following-and-why)
13. [Appendix A: Citation index](#appendix-a-citation-index)
14. [Appendix B: One-page SOP cheat sheet](#appendix-b-one-page-sop-cheat-sheet)

---

## How to use this playbook

This is a **Standard Operating Procedure**, not a survey of opinions. Every recommendation is an action. Every action is sourced to one or more of the 10 experts I researched, with reasoning that includes when to deviate from it.

If you are a **solo founder**, treat sections 3 → 7 as a checklist. If you lead a **team**, the same sections become the process you train, QA, and review against.

> **Reading order:** Read §1–§3 once. Then run §4–§7 end-to-end on your next 5 pieces of content before judging the playbook.

---

## Core thesis & guiding principles

> **AI replaces the typing. It does not replace the thinking.** Speed without judgment is how you publish 1,000 pages that no one — including Google or ChatGPT — trusts.

**The six non-negotiables this playbook is built on:**

| # | Principle | Source |
|---|-----------|--------|
| 1 | Human + AI > Either Alone — never ship zero-human-touch content | All 10 experts, unanimous (Matt Diggity, Nathan Gotch, Julian Goldie, Lily Ray, Gael Breton, Ross Hudgens, Mark Webster, Matt Wolfe, Bernard Huang, Kevin Indig) |
| 2 | E-E-A-T is the Great Filter — Experience is the new moat | Lily Ray; reinforced by Matt Diggity, Kevin Indig, Bernard Huang, Gael Breton |
| 3 | Systems over tools — SOPs beat prompt hacks | Nathan Gotch ("a well-documented SOP with a mediocre tool outperforms ad-hoc use of the best tool"); reinforced by Ross Hudgens, Matt Wolfe, Mark Webster |
| 4 | Quality > Quantity — the 80/20 rule applies in reverse: 80% of pure-AI content fails, 80% of enhanced content wins | Gael Breton (the "Enhancement Gap"); reinforced by Lily Ray, Kevin Indig |
| 5 | GEO (Generative Engine Optimization) is now part of the job, not a future project | Bernard Huang ("citation is the new ranking"); reinforced by Matt Diggity, Kevin Indig, Lily Ray, Nathan Gotch |
| 6 | The funnel is shifting — invest less in top-of-funnel definitions, more in mid/bottom-funnel proof | Nathan Gotch, Kevin Indig, Lily Ray |

If a recommendation in this playbook violates one of these, it has been deleted or flagged in §8 and §9.

---

## Pre-flight: prerequisites before you write a single article

You don't have an AI content problem. You have an **author and entity problem** until this section is done. Skipping it is the #1 reason AI content fails.

### Step 0.1 — Name a real author for every piece

Create or update author bios with **verifiable** credentials, links to LinkedIn, prior bylines, and a real photo. Implement `Person` and `Organization` schema. Cross-link the author profile from every article.

> "E-E-A-T is the Great Filter. Without these signals, AI content will struggle to rank." — Lily Ray, in the cross-expert pattern analysis (see `research/pattern-analysis.md`, Pattern 2)

> "B2B content must be technically correct — AI drafts need expert review." — Kevin Indig (see `research/pattern-analysis.md`, Pattern 1)

### Step 0.2 — Document your current process before adding AI

If your current content process is not written down, adding AI will accelerate inconsistency, not output.

> "A well-documented SOP with a mediocre tool outperforms ad-hoc use of the best tool." — Nathan Gotch (see `research/knowledge-base.md`, §3)

> "Process design > tool selection." — Ross Hudgens (see `research/knowledge-base.md`, §1)

**Action:** Write a 1-page "current state" doc with stages, owners, time per stage, and bottlenecks. Save it. You will compare this to §4 after your first 5 articles.

### Step 0.3 — Optimize before you create

> "Optimize before you create." — Mark Webster (see `research/knowledge-base.md`, §6)

**Action:** Pull your top 50 pages from Google Search Console. Identify pages ranking positions 5–15 (optimization targets) and pages with declining traffic (update candidates). **Do not publish new AI content until at least 10 of these are improved.** This is the cheapest traffic you'll ever gain.

### Step 0.4 — Install the measurement layer

You cannot iterate on what you cannot measure.

| Metric | Tool | Cadence |
|--------|------|---------|
| Rankings, CTR | Google Search Console | Weekly |
| Organic traffic, conversions | GA4 | Weekly |
| AI referral traffic | GA4 referral segment (filter `chat.openai.com`, `perplexity.ai`, `gemini.google.com`, `copilot.microsoft.com`) | Monthly |
| AI citations (brand + URLs) | Manual: prompt 5 buyer-intent queries in ChatGPT/Perplexity monthly and log which URLs/brands are cited | Monthly |
| Brand mentions | Google Alerts + Mention.com | Weekly |
| Enhancement ratio | Qualitative QA scorecard (see §6) | Per piece |

This dual measurement setup (traditional + AI-era) is directly from Bernard Huang and Matt Diggity's "dual strategy" recommendation.

> "The Hybrid Strategy combining SEO + GEO." — Kevin Indig (see `research/report.md`, §6)
> "Dual Strategy Required — need both traditional SEO and GEO." — Matt Diggity (see `research/report.md`, §6)

### Step 0.5 — Build your prompt library (template)

You will not get good results from ad-hoc prompts. Save what works.

The canonical structure is Matt Diggity's **RTCC** framework — Role, Task, Context, Constraints — combined with **prompt chaining** (multiple focused prompts, not one big one).

```text
[ROLE] You are an expert [niche] SEO strategist with [X] years of experience in [sub-niche].
[TASK] [Single, specific deliverable — e.g., "Analyze the top 10 ranking pages for {keyword} and list the 5 most common H2s, the 3 unique angles missing from all of them, and 2 data points no one cites."]
[CONTEXT] Audience: [who]. Funnel stage: [TOF/MOF/BOF]. Brand voice: [link to voice doc].
[CONSTRAINTS] - Cite sources where claims are factual
              - Do not use these overused phrases: [list]
              - Output format: [table / bullets / markdown]
              - Word count: [X]
```

> "Prompt chaining — multiple focused prompts > one big prompt." — Matt Diggity (see `research/knowledge-base.md`, §3)

**Save every prompt that produced a publishable draft. Version it. Share it.** Matt Wolfe's prompt library practice applies directly here.

---

## The 6-Stage SOP (end-to-end)

This is the playbook's centerpiece. Every piece of content — whether a 600-word comparison page or a 4,000-word pillar — moves through these six stages. The AI/human split at each stage is explicit.

```
┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────┐
│ 1. Research │ -> │ 2. Outline │ -> │ 3. Draft   │ -> │ 4. Enhance │ -> │ 5. Optimize│ -> │ 6. Publish │
│  AI + Human │    │  AI + Human│    │  AI-led    │    │  HUMAN-led │    │  AI + Human│    │  HUMAN-led │
└────────────┘    └────────────┘    └────────────┘    └────────────┘    └────────────┘    └────────────�
       │                │                │                │                │                │
       └──── Quality Gate 1 ─────┘      │      └──── Quality Gate 3 ─────┘                │
                                        │                                                  │
                                  Quality Gate 2                                  Quality Gate 4
```

### Stage 1 — Research (AI-assisted, human-decided)

**Goal:** Decide *what* to write, *for whom*, and *what angle no one else owns*.

**AI does:**
- Cluster keywords by intent
- Pull the top 10 SERP results and extract common H2s, FAQs, entities cited
- Identify SERP features present (AI Overview, PAA, featured snippet, video pack)
- Generate "gap" list (topics the top results all miss)

**Human does:**
- Pick the angle. AI can list gaps; only a human can decide which gap is **defensible** for *this* brand
- Confirm business fit (does this serve a stage of the funnel we want?)
- Approve or reject the opportunity

**Output:** A one-page content brief with target keyword, search intent, angle, target SERP feature, internal links to include, and the named author.

> "Use AI for 80% of content creation, human for 20% enhancement." — Matt Diggity (see `research/knowledge-base.md`, §1)

> "Optimize before you create." — Mark Webster (see `research/knowledge-base.md`, §6)

**Quality Gate 1:** Brief must have a named author and a defensible angle. No angle = no article.

---

### Stage 2 — Outline (AI-generated, human-approved)

**Goal:** A structurally complete outline that satisfies search intent and reflects the angle.

**AI does:**
- Generates H2/H3 structure
- Suggests word count per section based on SERP norms
- Flags sections where original data or experience must be inserted (marked `[HUMAN]`)

**Human does:**
- Approves, edits, or rejects the structure
- Adds the `[HUMAN]` slots where experience, screenshots, or proprietary data go
- Confirms internal linking targets

**Output:** Approved outline with `[HUMAN]` slots clearly marked.

**Quality Gate 2:** Outline must have ≥ 2 `[HUMAN]` slots. If an outline has none, the article is not worth writing — you have nothing the top 10 results don't already have.

> "Content that combines AI efficiency with genuine human insight, original data, and real experience — the 'AI-assisted but human-validated' approach." — Lily Ray (see `research/pattern-analysis.md`, Pattern 1)

---

### Stage 3 — Draft (AI-led, human-supervised)

**Goal:** A complete first draft that hits the outline.

**Use prompt chaining, not one mega-prompt.** This is Matt Diggity's core workflow insight.

```
Prompt A (Section 1): "Using this outline and these [HUMAN] inputs, draft section 1 in [X] words."
Prompt B (Section 2): "..."
Prompt C (Enhancement marker): "Review the assembled draft. Flag any section that still sounds generic and needs a [HUMAN] rewrite."
```

**Human does:**
- Reviews the assembled draft for hallucinations and factual errors (do not trust the AI to fact-check itself)
- Marks sections that need expert rewrite
- Inserts any data, screenshots, quotes, or experience that AI cannot generate

**Output:** A marked-up draft with `[VERIFY]` and `[REWRITE]` flags.

> "AI speeds up every step but doesn't eliminate any — the human touch at the enhancement stage is what separates content that ranks." — Nathan Gotch (see `research/pattern-analysis.md`, Pattern 1)

> "B2B content must be technically correct — AI drafts need expert review." — Kevin Indig (see `research/pattern-analysis.md`, Pattern 1)

---

### Stage 4 — Enhance (HUMAN-led)

**This is the stage that decides whether you rank or disappear.** Skipping it is the most common and most expensive mistake.

**Human does:**
- Rewrite every flagged `[REWRITE]` section in their own voice, drawing on first-hand experience
- Insert original data: screenshots, test results, customer quotes, internal benchmarks
- Add the "Experience" signal Lily Ray identifies as the key differentiator
- Verify every factual claim and add citations

**AI does:**
- Suggests enhancements ("here's where a case study would strengthen the argument")
- Polishes transitions
- Flags weak claims

**Output:** The **Enhanced Draft**.

**Quality Gate 3 — the Enhancement Ratio check:**

| Signal | Required |
|--------|----------|
| First-hand experience present (story, screenshot, data) | ✅ |
| Original data or proprietary insight | ✅ |
| Cited sources for all factual claims | ✅ |
| Author's distinct point of view (not consensus) | ✅ |
| At least 1 section a human clearly wrote, not AI | ✅ |

If any row is missing, the piece is not publishable. This is the operationalization of Gael Breton's **Enhancement Gap**.

> "Use AI to speed up research, outlining, and drafting — but the expertise, unique insights, and real-world examples must come from human experience." — Gael Breton (see `research/pattern-analysis.md`, Pattern 1)

> "Experience cannot be faked." — Lily Ray (see `research/knowledge-base.md`, §11)

---

### Stage 5 — Optimize (AI + Human)

**Goal:** Make the enhanced draft discoverable by both Google and AI answer engines.

**AI does:**
- Suggests title tag and meta description variants
- Proposes H1/H2 edits for keyword placement without stuffing
- Generates FAQ schema and Article schema JSON-LD
- Suggests internal links from existing relevant content
- Produces a TL;DR / key takeaways block for AI citation

**Human does:**
- Final approval of title and meta (clicks are a human judgment)
- Validates schema with Google's Rich Results Test
- Confirms internal links are contextually correct
- Adds the "Information Gain" elements Bernard Huang calls out: definitions, statistics, original quotes — the things AI models prefer to cite

> "AI models prefer well-structured, factually accurate content — this is the new optimization baseline." — Bernard Huang (see `research/pattern-analysis.md`, Pattern 1)

> "Entity Authority is the New Domain Authority." — Bernard Huang (see `research/knowledge-base.md`, §11)

---

### Stage 6 — Publish & Distribute (HUMAN-led)

**Goal:** Get the content cited and linked, not just indexed.

**Human does:**
- Publishes with correct schema, author byline, and date
- Submits in GSC for indexing if the page is high-priority
- Shares in 2–3 relevant communities (LinkedIn, Slack groups, niche subreddits, internal newsletter)
- Emails 2–3 people who might genuinely want to link to it (outreach, not spam)
- Logs the piece in a tracking sheet with target keyword, author, publish date, and intended funnel stage

**Quality Gate 4:** The piece must have a measurable goal (target keyword, target funnel stage, target conversion). No goal = don't publish.

> "Revenue-first content strategy: Start with revenue goals → Work backward to content." — Ross Hudgens (see `research/knowledge-base.md`, §6)

> "AI doesn't create growth; it accelerates the growth flywheel that's already in place." — Mark Webster (see `research/pattern-analysis.md`, Pattern 1)

---

## GEO: the second half of the workflow

Traditional SEO gets you a blue link. **GEO gets you cited by ChatGPT, Perplexity, and Google AI Overviews.** In a B2B context, an AI citation often matters more than a #3 ranking, because the buyer never clicks through.

GEO is not a separate workflow. It is a set of edits applied during Stages 4, 5, and 6.

### The GEO checklist (applied per piece)

- [ ] Lead each section with a **direct, citation-ready answer** to one likely question (1–2 sentences, factually dense)
- [ ] Add **FAQ schema** for 3–5 long-tail questions the piece answers
- [ ] Use **definition-style formatting** for every key concept ("X is [definition]. It works by [mechanism].")
- [ ] Include **statistics with named sources and dates** ("According to [Source], [Year]: [stat]")
- [ ] Add **About-the-Author markup** linking the author to their entity (LinkedIn, ORCID, company bio)
- [ ] Use **Article schema with author, datePublished, dateModified, publisher**
- [ ] End each piece with a **TL;DR block** in 3–5 bullets
- [ ] Cross-publish the same facts in 2 external properties the brand controls (LinkedIn article, guest post, YouTube description) — this builds **entity authority** across the web

> "Factual accuracy. Clear structure. Entity authority. Citation tracking. Iterative improvement." — Bernard Huang, the 5 pillars of GEO (see `research/knowledge-base.md`, §4)

> "GEO is the future." — Bernard Huang (see `research/knowledge-base.md`, §11)

> "AI Overviews Are Reshaping Search — content strategy must adapt." — Lily Ray (see `research/pattern-analysis.md`, Pattern 4)

### Monthly GEO ritual

1. Pick 10 buyer-intent queries ("best [category] for [use case]", "[competitor] vs [you]", "how to [problem you solve]")
2. Prompt ChatGPT, Perplexity, and Google AI Overviews with each
3. Log which URLs/brands get cited and the verbatim citation
4. Identify the gap — is the brand cited at all? For which queries?
5. Write or update the 2–3 highest-leverage pieces to close the gap

This is the only GEO metric that compounds. AI referral traffic from GA4 is a lagging indicator; the citation log is a leading indicator.

---

## Quality gates & the enhancement ratio

Quality gates are the reason a 5-person team can publish 30 pieces/month without quality collapse. They are also what Ross Hudgens calls "the most important concept for scaling."

### The 4 gates (recap)

| Gate | Question it answers | What blocks publication |
|------|--------------------|-----------------------|
| **Gate 1 — Brief** | Is this piece worth writing? | No named author, no defensible angle |
| **Gate 2 — Outline** | Is the structure unique? | Zero `[HUMAN]` slots in the outline |
| **Gate 3 — Enhancement** | Does this piece have something no AI can generate? | Missing any row of the Enhancement Ratio table |
| **Gate 4 — Goal** | How will we know if it worked? | No target keyword / funnel stage / conversion defined |

### The Enhancement Ratio (operational definition)

I am formalizing Gael Breton's "Enhancement Gap" as a **measurable ratio**:

> **Enhancement Ratio = (Human-added words + human-added data points + original media) / (Total words + total claims)**

Target: **at least 30%**. Below 20%, the piece is commodity content. Below 10%, it is AI slop.

This is my operationalization, not an expert number — see §10 for the rationale and §11 for the weakness.

> "Most AI SEO claims are overhyped." — Gael Breton (see `research/pattern-analysis.md`, §2 Contrarian View)

> "AI slop is the new spam." — Lily Ray (see `research/knowledge-base.md`, §11)

---

## Scaling rules

The playbook scales linearly with team size — but the failure modes are predictable. These rules prevent the predictable failures.

| Scale | Pieces/month | Approach | Hard rule |
|-------|--------------|----------|-----------|
| **Solo** | 1–10 | All 6 stages, one person | Never skip Stage 4. Outsource Stage 5 only. |
| **Small team (3–5)** | 10–50 | Stage owners per role | Stage 4 (Enhance) is owned by a named expert, not "the team" |
| **Mid team (5–15)** | 50–150 | Specialization + quality gates | Every piece passes all 4 gates; weekly QA sample of 10% |
| **Programmatic** | 150+ | Templates + AI + per-page QA | Every page still has a `[HUMAN]` slot. No exceptions. |

### Programmatic SEO — special case

Programmatic SEO (Julian Goldie's specialty) only works in narrow conditions. The playbook's position:

**Use programmatic when:**
- You have unique structured data per page (Kevin Indig's B2B use cases: integrations, comparisons, locations)
- You can prove each generated page is genuinely unique — not spun
- You have a Quality Gate 3 enforcement at scale (this is the unsolved problem for most teams)

**Don't use programmatic when:**
- The data isn't unique (e.g., scraped public data with no angle)
- You can't staff per-page human enhancement
- The topic is YMYL (Your Money or Your Life) — Google is harsher here, and Lily Ray is unambiguous about E-E-A-T in these categories

> "Each page must be genuinely unique — Not spun content with minor variations." — Gael Breton, Lily Ray (see `research/knowledge-base.md`, §5)

> "Data quality drives content quality — Bad data = bad pages." — Julian Goldie (see `research/knowledge-base.md`, §5)

> "Start with a small test set — Validate before scaling." — Nathan Gotch (see `research/knowledge-base.md`, §5)

---

## Where experts disagree

A SOP that pretends experts agree on everything is dishonest. Here are **four** disagreements that materially change how you execute the playbook.

### Disagreement 1 — How much human input is the minimum?

| | Position | Source |
|---|----------|--------|
| **Conservative** | "AI-assisted but human-validated." Content must be built around genuine expertise; AI is an assistant only. | Lily Ray, Gael Breton |
| **Moderate** | 80/20 split: AI produces the bulk, human adds the critical 20%. | Matt Diggity |
| **Aggressive** | AI can produce 90%+ at scale; humans focus on quality gates and strategic decisions. | Julian Goldie |

**My position: Moderate, with a hard floor.** I take Matt Diggity's 80/20 as the *target*, but I enforce Lily Ray/Gael Breton's floor via Quality Gate 3 (the Enhancement Ratio must be ≥ 30%).

**Why:** Lily Ray and Gael Breton are correct that the AI-detection/quality floor is real — but Julian Goldie's scale experiments prove the 80/20 split works in practice. The disagreement is more about emphasis than outcome: Diggity and Goldie optimize for output, Ray and Breton optimize for survivability against future Google updates. The right answer is to set the target high enough that you get Lily Ray's survivability *and* Julian Goldie's velocity.

### Disagreement 2 — Is AI detection worth fighting?

| | Position | Source |
|---|----------|--------|
| **Skeptic** | AI detection tools are unreliable; results are inconsistent across tools. Stop wasting time. Focus on quality. | Gael Breton |
| **Pragmatist** | Quality is the real defense; don't hide AI use, but don't advertise it either. | Lily Ray |
| **Empiricist** | Anti-detection is pointless — focus on making content genuinely helpful. | Matt Diggity |

**My position: Agreed with the skeptics. Do not buy AI detection tools. Do not run your content through them. Spend that time on Stage 4.**

**Why:** All three are aligned in practice even if framed differently. The minority position — that AI detection is a useful signal — comes from tool vendors, not from any of my 10 sources. If you want a signal that AI content is weak, use the Enhancement Ratio check from §6. It tells you the same thing, but actionably.

### Disagreement 3 — Top-of-funnel investment in the AI era

| | Position | Source |
|---|----------|--------|
| **Reduce** | Top-of-funnel informational queries are eaten by AI Overviews. Cut investment. | Nathan Gotch, Kevin Indig |
| **Repurpose** | Top-of-funnel is still brand-building; just change what you publish there. | Lily Ray |
| **Double down** | Top-of-funnel is where you build topical authority at scale. AI Overviews cite authoritative clusters. | Julian Goldie |

**My position: Repurpose, don't reduce.** Lily Ray is closest to right, but with a Nathan Gotch correction on what to publish.

**Why:** Nathan Gotch is correct that *definitions and glossaries* are dead (ChatGPT answers them in 2 sentences). Julian Goldie is correct that *topical authority clusters* still get cited. The reconciliation: keep the cluster, but stop writing individual TOF articles. Instead, publish **3–5 pillar pieces per cluster** with deep, citable content. Use internal linking from supporting TOF content that *exists to feed the pillars*, not to rank on its own.

### Disagreement 4 — Programmatic SEO as a default

| | Position | Source |
|---|----------|--------|
| **Yes, by default** | Programmatic > manual at scale. Build systems, generate hundreds of pages. | Julian Goldie |
| **Yes, but narrow** | Only when you have unique structured data per page (B2B integrations, comparisons). | Kevin Indig |
| **Mostly no** | Mass AI content is commodity content. The premium is in the human-added layer. | Lily Ray, Gael Breton |

**My position: Kevin Indig's narrow case.** Programmatic only when the data is genuinely unique per page.

**Why:** Julian Goldie's 54-site, 30,000-post experiment is real, but the conversion and revenue data from those experiments is rarely published. Kevin Indig's B2B SaaS framing — programmatic for *integrations*, *comparisons*, *use cases* — is where the data is structurally defensible. Lily Ray and Gael Breton are correct that programmatic without per-page human input produces commodity content at scale. The right answer is Julian Goldie's speed + Kevin Indig's constraints + Lily Ray's E-E-A-T floor.

---

## What I rejected and why

Two ideas I considered but explicitly did **not** include, with reasoning.

### Rejection 1 — The "fully automated content pipeline"

**The idea:** Use Matt Wolfe's automation hierarchy to build a fully automated, zero-human-input content pipeline that publishes daily. ("Manual → AI-Assisted → Semi-Automated → Fully Automated.")

**Why I rejected it:** Every expert who has *actually shipped at scale* (Matt Diggity's case studies, Nathan Gotch's 7-Step SOP, Kevin Indig's content moat model) includes a human in the loop. The "fully automated" tier in Matt Wolfe's hierarchy is a *technical possibility*, not a recommended destination. The risk profile — a Google Helpful Content update hitting a site with no human-reviewed pages — is catastrophic and irreversible.

**What I kept instead:** Semi-automated with mandatory human checkpoints at Gates 2, 3, and 4. This gets ~70% of the velocity benefit and ~95% of the safety.

### Rejection 2 — "Just write more, faster"

**The idea:** Julian Goldie's framing — that the path to AI SEO success is producing more pages, faster. (54 sites, 30,000 posts, 57 days.)

**Why I rejected it:** The "more, faster" framing is correct *as a tactic*, wrong *as a strategy*. Eight of the 10 experts explicitly endorse Quality > Quantity. Lily Ray's research into Helpful Content update recoveries consistently shows that the recovery move is to **prune** thin content, not produce more. Kevin Indig's scarcity principle is unambiguous: commodity content (which "more, faster" produces) is declining in value; premium content is growing.

**What I kept instead:** Mark Webster's "optimize before you create" + Nathan Gotch's 7-Step SOP as the *strategy*, with Julian Goldie's programmatic templates reserved for the narrow case where each page is genuinely unique.

---

## My original ideas

These are ideas I did **not** find in any of my 10 sources. I include them because they are the parts of the playbook that would be missing if I had only synthesized.

### Original Idea 1 — The "Enhancement Ratio" as a measurable gate

**The idea:** Make Gael Breton's qualitative "Enhancement Gap" into a quantitative score: `(human words + human data points + original media) / (total words + total claims)`, with a floor of 30%.

**Why it could work:**
- It is the first time "human value-add" is operationalized into something a content lead can QA against, not argue about
- It scales linearly with team size (an editor can score 10 pieces in 30 minutes)
- It directly maps to Google's E-E-A-T "Experience" signal, which Lily Ray identifies as the key differentiator
- It catches the failure mode that hurts most: AI content that *reads* fine but has no human in it

**What it cannot do:** It cannot measure *quality* of human input — only quantity. A piece can hit 30% enhancement and still be mediocre. Pair it with the named-author and editorial review for that.

**Why I didn't find this in my sources:** The 10 experts describe the Enhancement Gap and the experience signal, but none operationalized it into a number. This is the single most useful thing I can add to the conversation.

### Original Idea 2 — The "Citation Log" as the leading GEO indicator

**The idea:** Instead of waiting for AI referral traffic (a lagging indicator in GA4 that most teams don't even have set up), maintain a monthly log of the top 10 buyer-intent prompts in ChatGPT, Perplexity, and Google AI Overviews, recording which URLs and brands are cited verbatim.

**Why it could work:**
- It is the only GEO signal that does not depend on a third-party tool that may or may not exist next year
- It surfaces *which queries you should be cited for*, not just whether you are
- It feeds directly back into Stage 1 (Research): gaps in the citation log become the next content briefs
- It is a 30-minute monthly ritual, not a project

**What it cannot do:** It cannot tell you *why* a competitor was cited and you weren't. That still requires reading their piece and applying the GEO checklist.

**Why I didn't find this in my sources:** Bernard Huang talks about GEO frameworks and citation tracking; Kevin Indig talks about hybrid SEO+GEO. None of them specified the operational ritual of a monthly citation log. This is the "what to do Monday morning" version of GEO that the sources don't quite spell out.

### Original Idea 3 — The "Brief Rejection Meeting" (15 minutes, weekly)

**The idea:** Before any Stage 2 outline is produced, the content lead spends 15 minutes reviewing the week's Stage 1 briefs and explicitly rejecting the ones without a defensible angle.

**Why it could work:**
- It is the cheapest place in the pipeline to kill a bad idea. Rejecting a brief takes 30 seconds; rejecting a finished article takes 3 hours and a political fight
- It forces the strategic question — *why us, why now, why this angle?* — to be answered before any AI is invoked
- It is the operational embodiment of Nathan Gotch's "start with a small test set" and Lily Ray's "experience cannot be faked"

**Why I didn't find this in my sources:** Nathan Gotch's SOP and Ross Hudgens' quality gates are about *content*, not about *briefs*. The brief-rejection ritual is implicit in their writing but never made explicit. This is the single highest-leverage process change in the playbook.

---

## Weaknesses of this playbook

I would rather list these myself than have you discover them.

### 1. The Enhancement Ratio has not been validated

I invented the ≥30% threshold. There is no published study that says 30% is the right number. It could be 15%, it could be 50%. The number is defensible because it forces a human to be in the content, but it is not empirically calibrated.

**What to do:** Treat 30% as a starting hypothesis. After 90 days, look at your top 10 and bottom 10 pieces by performance and check the correlation with their Enhancement Ratio. Adjust the threshold based on your data.

### 2. The playbook assumes a B2B context

Six of the 10 experts I researched work primarily in B2B (Kevin Indig, Mark Webster, Bernard Huang, Nathan Gotch, Ross Hudgens, Lily Ray). The playbook is calibrated for B2B SaaS. Affiliate sites (Gael Breton's domain) and pure publishers (Julian Goldie's programmatic tests) have different unit economics and would tune the Quality Gates differently — likely with a higher enhancement floor and a stricter Gate 1.

### 3. The GEO measurement layer is mostly manual

The monthly Citation Log (§GEO) is a 30-minute ritual. It is also manual and does not scale past ~20 buyer-intent queries. As AI search matures, third-party citation-tracking tools will emerge. Until then, this is the best you can do without buying a tool you cannot yet verify.

### 4. The playbook does not address distribution beyond SEO

All 10 experts are SEO-pure. The playbook says "share in 2–3 relevant communities" in Stage 6, but does not specify paid social, email, partnerships, or community-led growth. If your growth model depends on distribution channels outside SEO, this playbook covers ~60% of your problem.

### 5. Assumes a stable Google

The playbook is written in mid-2026. Google's Helpful Content updates, AI Overviews rollout, and potential algorithm shifts in 2026–2027 could materially change the weighting of the Quality Gates. The enhancement-and-experience thesis is robust to Google changes; the specific operational numbers are not.

### 6. Does not solve the "founder bottleneck"

Stage 4 (Enhance) requires a human with first-hand experience. In a small team, that human is often the founder. The playbook does not solve the bottleneck of founder time — it makes the founder's time more productive per piece, but it does not reduce the total hours.

### 7. No answer for "what if we are in a niche where no human has first-hand experience?"

This is a real failure mode for thin-author sites. If you are publishing in a niche where the named author has no verifiable experience, no SOP will save you. Stage 0.1 (Name a real author) is the place this is caught — but it can be cheated, and the playbook does not have a mechanism to detect that cheat at scale.

---

## Who I would NOT recommend following and why

I researched 10 experts. I am explicitly **not** recommending that you follow 2 of them without significant caveats.

### Not recommended: Julian Goldie (without the Kevin Indig filter)

**Why I am reluctant:** Julian Goldie is the most aggressive scale advocate in the research — 54 sites, 30,000 posts, 57 days, the "AI SEO Mastery Ladder," the 24-hour ranking framework. He is also the expert whose case studies most consistently lack the long-term sustainability data.

**The specific concern:** His content is heavily oriented toward *getting rankings fast*. The playbook's thesis — that E-E-A-T and the Experience signal determine who survives the next Helpful Content update — is closer to Lily Ray and Gael Breton. If you follow Julian Goldie without the Lily Ray filter, you will publish at a speed that is genuinely impressive, but you will be exposed to a single algorithm update that disproportionately hits thin programmatic content.

**When he is still the right person to learn from:** Programmatic SEO with genuinely unique structured data per page (his niche fits this), and as a forcing function for your own velocity. Use his frameworks for the *mechanics*, not the *strategy*.

### Not recommended: Matt Wolfe (without grounding)

**Why I am reluctant:** Matt Wolfe's content is mostly about AI *tools* and AI *workflows*, not SEO specifically. His "Future Tools" framing — what tool just launched, how to chain it — is interesting but it has a half-life. The tools he reviews in 2026 will be different in 2027. The playbook's thesis is built on systems (Nathan Gotch) and quality signals (Lily Ray) — not on tools.

**The specific concern:** Following Matt Wolfe as a *primary* source will lead you to chase tool releases instead of building durable SOPs. This is the exact failure mode Nathan Gotch warns about: "Tool dependency — relying on one tool that changes or fails."

**When he is still the right person to learn from:** Workflow automation patterns and tool combinations. Use his content to inform Stage 5 (Optimize) tool choices, not to drive your overall strategy.

### Honorable mentions (recommended with light caveats)

- **Gael Breton and Mark Webster** are co-founders at Authority Hacker and share frameworks. Their advice is generally high-quality but skews toward the affiliate/authority site model, not pure B2B SaaS. Use with a B2B adjustment.
- **Nathan Gotch** is the cleanest SOP thinker in the research. If you only follow one person, follow him.
- **Bernard Huang** is the GEO pioneer. His content is forward-looking and may be 6–12 months ahead of measurable results. Use as a leading indicator, not a current playbook.
- **Kevin Indig, Ross Hudgens, Lily Ray, Matt Diggity** are the four I would follow without caveat. They are mutually reinforcing and they are where the playbook's thesis comes from.

---

## Appendix A: Citation index

Every recommendation in this playbook is traceable to one or more of the 10 experts. Use this index to dig deeper.

| Expert | Most-used sections | Best at answering |
|--------|--------------------|--------------------|
| **Matt Diggity** | Stages 2, 3, 5; RTCC prompts; prompt chaining | "How do I prompt well?" |
| **Nathan Gotch** | Core thesis; §Pre-flight; §Scaling rules | "How do I build a system?" |
| **Julian Goldie** | §Scaling rules (programmatic); GEO (with caveat) | "How do I scale fast?" |
| **Lily Ray** | Quality Gates 1, 3; E-E-A-T; funnel | "What does Google actually reward?" |
| **Gael Breton** | Quality Gate 3 (Enhancement Ratio); Rejection 2 | "What should I avoid?" |
| **Ross Hudgens** | §Scaling; Stage 6 (revenue-first) | "How do I scale without collapse?" |
| **Mark Webster** | §Pre-flight 0.3 (optimize before create) | "Where is the ROI?" |
| **Matt Wolfe** | Stage 5 (tool choices) | "What tools should I use?" |
| **Bernard Huang** | §GEO; Pre-flight 0.4 (measurement) | "How do I win in AI search?" |
| **Kevin Indig** | §Disagreement 4; Stage 4 (B2B accuracy) | "How do I win in B2B SaaS?" |

Full source material for each citation is in the corresponding file in `research/linkedin-posts/` and `research/youtube-transcripts/`.

---

## Appendix B: One-page SOP cheat sheet

```
PRE-FLIGHT
  ☐ Named author with verifiable bio + schema
  ☐ Current process documented
  ☐ Top 50 existing pages optimized first
  ☐ Measurement layer (GSC + GA4 + AI referral + citation log)

STAGE 1 — RESEARCH  (AI + Human)
  Output: Content brief with target keyword, intent, angle, author, goal
  Gate 1: Defensible angle exists?

STAGE 2 — OUTLINE  (AI + Human)
  Output: Outline with ≥ 2 [HUMAN] slots
  Gate 2: Are the [HUMAN] slots real?

STAGE 3 — DRAFT  (AI-led)
  Use prompt chaining. Flag [VERIFY] and [REWRITE].

STAGE 4 — ENHANCE  (HUMAN-led)
  Rewrite [REWRITE] sections in your voice.
  Insert original data, screenshots, experience.
  Output: Enhanced draft
  Gate 3: Enhancement Ratio ≥ 30%?

STAGE 5 — OPTIMIZE  (AI + Human)
  ☐ Title + meta approved
  ☐ FAQ + Article schema validated
  ☐ GEO checklist complete (definitions, stats, TL;DR)
  ☐ Internal links added

STAGE 6 — PUBLISH  (HUMAN-led)
  ☐ Submitted for indexing if high-priority
  ☐ Shared in 2–3 communities
  ☐ Logged in tracking sheet (keyword, author, date, funnel stage)
  Gate 4: Does this piece have a measurable goal?

MONTHLY RITUAL
  ☐ Citation log: 10 buyer-intent prompts × ChatGPT + Perplexity + AI Overviews
  ☐ Update top 3 under-cited pieces using GEO checklist
  ☐ Review Enhancement Ratio correlation with performance
  ☐ Brief rejection meeting (15 min)
```

---

*This playbook synthesizes research from 30+ YouTube videos and 30 LinkedIn posts across 10 SEO/AI experts collected in June 2026. For the underlying source material, see `research/report.md`, `research/knowledge-base.md`, `research/pattern-analysis.md`, `research/action-plan.md`, `research/sources.md`, and the per-expert files in `research/linkedin-posts/` and `research/youtube-transcripts/`.*
