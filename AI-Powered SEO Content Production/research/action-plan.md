# AI-Powered SEO Content Production: Action Plan

**A practical, step-by-step implementation guide based on expert research**

---

## How to Use This Plan

This action plan translates the research findings into concrete, prioritized actions. Each action includes:
- **Priority:** 🔴 Critical (do first) | 🟡 Important (do soon) | 🟢 Valuable (do when ready)
- **Timeline:** Estimated time to complete
- **Owner:** Who should own this action
- **Dependencies:** What must be done first
- **Success Metric:** How to know it's working

---

## Phase 1: Foundation (Weeks 1-2)

### 1.1 Document Your Current Content Process

**Priority:** 🔴 Critical  
**Timeline:** 2-3 hours  
**Owner:** Content Lead  
**Dependencies:** None  
**Success Metric:** Written SOP covering every step of your current workflow

**Actions:**
- [ ] Map your current content production workflow step-by-step
- [ ] Identify who does what at each stage
- [ ] Document average time per stage and per piece of content
- [ ] Note bottlenecks and pain points
- [ ] Record current output volume (pieces per week/month)
- [ ] Save as a living document (Google Doc, Notion, etc.)

**Why:** You can't improve what you haven't defined. Nathan Gotch: "Document everything." Ross Hudgens: "Process design > tool selection."

---

### 1.2 Audit Existing Content

**Priority:** 🔴 Critical  
**Timeline:** 4-8 hours (depending on site size)  
**Owner:** SEO Lead  
**Dependencies:** None  
**Success Metric:** Prioritized list of content to optimize vs. create

**Actions:**
- [ ] Pull top 50 pages by traffic from Google Search Console
- [ ] Identify pages ranking positions 5-15 (optimization opportunities)
- [ ] Identify pages with declining traffic (update candidates)
- [ ] Identify thin or low-quality pages (prune or enhance)
- [ ] Identify content gaps (topics you should cover but don't)
- [ ] Create a prioritized content optimization queue

**Why:** Mark Webster: "Optimize before you create." Existing content is your highest-ROI opportunity.

---

### 1.3 Build E-E-A-T Infrastructure

**Priority:** 🔴 Critical  
**Timeline:** 4-6 hours  
**Owner:** Content Lead + Web Developer  
**Dependencies:** None  
**Success Metric:** Author entities, schema markup, and trust signals in place

**Actions:**
- [ ] Create or update author bios with verifiable credentials
- [ ] Add author schema markup (Person, Organization)
- [ ] Create/update About page with company expertise and credentials
- [ ] Add contact information and transparency pages
- [ ] Set up or update Google Knowledge Panel for key authors
- [ ] Ensure author social profiles are consistent and linked
- [ ] Add Article schema markup with author and publisher info
- [ ] Create a process for attributing content to real, credentialed authors

**Why:** Lily Ray: E-E-A-T is the "Great Filter." Without these signals, AI content will struggle to rank.

---

### 1.4 Set Up Performance Tracking

**Priority:** 🟡 Important  
**Timeline:** 2-3 hours  
**Owner:** SEO Lead  
**Dependencies:** None  
**Success Metric:** Dashboard tracking both traditional and AI-era metrics

**Actions:**
- [ ] Set up Google Search Console (if not already)
- [ ] Create a rankings tracking spreadsheet or tool (Ahrefs, SEMrush, etc.)
- [ ] Set up traffic and conversion tracking in Google Analytics
- [ ] Create a content performance dashboard
- [ ] Add AI referral traffic tracking (filter for ChatGPT, Perplexity, etc.)
- [ ] Set up brand mention monitoring (Google Alerts, Mention, etc.)
- [ ] Create a weekly reporting template

**Key Metrics to Track:**
| Metric | Tool | Frequency |
|--------|------|-----------|
| Rankings | GSC / Ahrefs | Weekly |
| Organic Traffic | GA4 | Weekly |
| Click-Through Rate | GSC | Monthly |
| Conversions | GA4 | Monthly |
| AI Referral Traffic | GA4 | Monthly |
| Brand Mentions | Google Alerts | Weekly |
| AI Citations | Manual check | Monthly |

---

## Phase 2: AI Integration (Weeks 3-4)

### 2.1 Build Your Prompt Library

**Priority:** 🔴 Critical  
**Timeline:** 4-6 hours  
**Owner:** Content Lead  
**Dependencies:** 1.1 (documented current process)  
**Success Metric:** Tested prompts for each production stage

**Actions:**
- [ ] Create prompt for keyword research and opportunity identification
- [ ] Create prompt for search intent mapping
- [ ] Create prompt for content outline generation
- [ ] Create prompt for first draft generation
- [ ] Create prompt for SEO optimization (title, meta, headers)
- [ ] Create prompt for content enhancement suggestions
- [ ] Create prompt for fact-checking and citation verification
- [ ] Create prompt for internal linking suggestions
- [ ] Test each prompt with 3+ content pieces
- [ ] Refine prompts based on output quality
- [ ] Document prompts in a shared library

**Prompt Engineering Best Practices (from Matt Diggity):**
- Use **prompt chaining** — multiple focused prompts > one big prompt
- Use **expert persona prompts** — instruct AI to write from a specific expert's perspective
- Include **specific constraints** — word count, tone, structure, audience
- Provide **examples** of desired output format
- Iterate and refine based on results

**Sample Prompt Chain:**
```
Prompt 1 (Research): "Analyze the top 10 ranking pages for [keyword]. 
Identify common topics, unique angles, and content gaps."

Prompt 2 (Outline): "Based on this research, create a comprehensive 
content outline for [keyword] that covers all important topics 
and includes a unique angle based on [your expertise]."

Prompt 3 (Draft): "Write a [word count] article following this outline 
for [audience]. Use a [tone] tone. Include specific examples 
and data points."

Prompt 4 (Enhancement): "Review this draft and identify sections 
that lack personal experience, original data, or unique insight. 
Suggest specific enhancements for each."

Prompt 5 (Optimization): "Optimize this content for [keyword]. 
Improve the title tag, meta description, header structure, 
and internal linking opportunities."
```

---

### 2.2 Implement the 5-Stage Workflow

**Priority:** 🔴 Critical  
**Timeline:** 1-2 weeks to implement and test  
**Owner:** Content Lead  
**Dependencies:** 1.1, 2.1  
**Success Metric:** Documented workflow producing consistent content

**Actions:**
- [ ] Define the 5 stages: Research → Planning → Drafting → Enhancement → Optimization
- [ ] Assign owners for each stage
- [ ] Create templates for each stage's output
- [ ] Implement the AI prompts from your library at each stage
- [ ] Run 3-5 test pieces through the complete workflow
- [ ] Identify and fix bottlenecks
- [ ] Document the refined workflow as your SOP

**Stage Details:**

| Stage | AI Role | Human Role | Output |
|-------|---------|------------|--------|
| **1. Research** | Keyword research, competitor analysis, topic ideation | Strategic prioritization, angle selection | Content brief |
| **2. Planning** | Outline generation, structure suggestions | Angle approval, resource allocation | Approved outline |
| **3. Drafting** | First draft generation, data synthesis | Prompt engineering, draft direction | AI draft |
| **4. Enhancement** | Enhancement suggestions, fact-check prompts | Experience, data, expertise, unique insight | Enhanced content |
| **5. Optimization** | SEO optimization, schema, internal linking | Final review, publishing decision | Published content |

---

### 2.3 Add Quality Gates

**Priority:** 🔴 Critical  
**Timeline:** 2-3 hours  
**Owner:** Content Lead  
**Dependencies:** 2.2  
**Success Metric:** Quality checklist applied to every piece of content

**Actions:**
- [ ] Create a quality gate checklist (see below)
- [ ] Insert quality gates between each production stage
- [ ] Define pass/fail criteria for each gate
- [ ] Assign quality gate reviewers
- [ ] Test with 3+ content pieces
- [ ] Refine criteria based on results

**Quality Gate Checklist:**

**After Research & Planning:**
- [ ] Content opportunity is validated by search data
- [ ] Search intent is correctly mapped
- [ ] Unique angle is defined
- [ ] Content brief is complete and approved

**After Drafting:**
- [ ] Content covers all required topics
- [ ] Structure follows the approved outline
- [ ] Basic SEO elements are in place
- [ ] Content is readable and well-formatted

**After Enhancement (THE CRITICAL GATE):**
- [ ] Content includes personal experience or first-hand accounts
- [ ] Factual claims are verified and cited
- [ ] Content provides unique value beyond AI-only output
- [ ] Author credentials and E-E-A-T signals are present
- [ ] Content matches search intent
- [ ] Content is original (not duplicative)

**After Optimization:**
- [ ] Title tag is compelling and keyword-optimized
- [ ] Meta description is written and optimized
- [ ] Header structure is logical and keyword-rich
- [ ] Internal links are relevant and strategic
- [ ] Schema markup is implemented
- [ ] Content is ready for publishing

**Why:** Ross Hudgens: Quality gates at every production stage ensure consistency at scale.

---

### 2.4 Start the 80/20 Approach

**Priority:** 🟡 Important  
**Timeline:** Ongoing  
**Owner:** Content Team  
**Dependencies:** 2.2, 2.3  
**Success Metric:** Every piece of content includes human enhancement

**Actions:**
- [ ] Define what AI handles (the "80%"): research, outlining, drafting, optimization
- [ ] Define what humans handle (the "20%"): experience, expertise, unique insight, quality control
- [ ] Create an "Enhancement Checklist" for each content type
- [ ] Train team on the Enhancement Gap concept
- [ ] Track time spent on AI vs. human stages
- [ ] Measure content performance by enhancement level

**The Enhancement Gap (Gael Breton):**
The difference between AI content that ranks and AI content that doesn't is the human-added value. This includes:
- Personal experience and first-hand accounts
- Original data from proprietary research
- Expert quotes and perspectives
- Unique insights AI cannot generate
- Nuanced opinions reflecting genuine expertise

---

## Phase 3: Scale & Optimize (Weeks 5-8)

### 3.1 Shift Funnel Focus

**Priority:** 🟡 Important  
**Timeline:** 2-4 weeks  
**Owner:** Content Strategy Lead  
**Dependencies:** 1.2 (content audit)  
**Success Metric:** Increased mid/bottom-funnel content production

**Actions:**
- [ ] Audit current content by funnel stage (top/mid/bottom)
- [ ] Identify mid and bottom-funnel keyword opportunities
- [ ] Create content templates for high-value funnel stages:
  - Comparison pages (vs. competitors)
  - Use-case pages (specific applications)
  - Case study pages (real results)
  - Integration pages (ecosystem content)
  - Technical documentation (product-specific)
- [ ] Prioritize mid/bottom-funnel content in production queue
- [ ] Track conversion rates by funnel stage

**Why:** Kevin Indig and others agree: AI is eating top-of-funnel. The real opportunity is in content that influences purchase decisions.

---

### 3.2 Launch GEO Strategy

**Priority:** 🟡 Important  
**Timeline:** 2-3 weeks  
**Owner:** SEO Lead  
**Dependencies:** 1.3 (E-E-A-T infrastructure)  
**Success Metric:** Content optimized for AI citations; tracking in place

**Actions:**
- [ ] Audit existing content for AI-citation-worthiness
- [ ] Restructure key pages for AI parsing:
  - Lead with clear, direct answers
  - Use definition-style formatting
  - Add FAQ schema and HowTo schema
  - Create comprehensive, authoritative content
- [ ] Build entity authority:
  - Ensure consistent NAP (Name, Address, Phone) across platforms
  - Create and maintain Google Knowledge Panel
  - Build presence on platforms AI models train on (Wikipedia, industry sites)
- [ ] Set up AI citation monitoring:
  - Monthly check: search for your brand in ChatGPT, Perplexity, Gemini
  - Track AI referral traffic in GA4
  - Monitor brand mentions across the web
- [ ] Create a GEO optimization checklist for new content

**Why:** Bernard Huang: "Citation is the new ranking." Being cited by AI models drives brand visibility and referral traffic.

---

### 3.3 Automate Workflows

**Priority:** 🟢 Valuable  
**Timeline:** 2-4 weeks  
**Owner:** Content Operations  
**Dependencies:** 2.2, 2.3  
**Success Metric:** Automated workflow with human checkpoints

**Actions:**
- [ ] Map the complete content production workflow (should be documented from 1.1)
- [ ] Identify automation opportunities at each stage
- [ ] Choose automation platform (Zapier, Make, n8n)
- [ ] Build automation for:
  - Research stage: AI keyword research → content brief template
  - Drafting stage: Brief → AI draft generation
  - Optimization stage: Content → SEO analysis → optimization suggestions
- [ ] Insert human checkpoints at:
  - After research (approve brief)
  - After drafting (review quality)
  - After enhancement (approve for publishing)
- [ ] Test automated workflow with 5+ content pieces
- [ ] Measure time savings and quality impact

**Matt Wolfe's Automation Hierarchy:**
1. Manual → 2. AI-Assisted → 3. Semi-Automated → 4. Fully Automated

**Move up gradually, not all at once.**

---

### 3.4 Scale Production

**Priority:** 🟢 Valuable  
**Dependencies:** 2.2, 2.3, 3.3  
**Success Metric:** Increased output with maintained or improved quality metrics

**Actions:**
- [ ] Baseline current output and quality metrics
- [ ] Increase output by 25% using the documented workflow
- [ ] Monitor quality metrics (rankings, traffic, engagement)
- [ ] If quality holds, increase by another 25%
- [ ] Continue incremental scaling while quality holds
- [ ] If quality declines, stop scaling and fix the process first

**Scaling Levels:**

| Level | Output | Approach | Prerequisite |
|-------|--------|----------|-------------|
| **1. Startup** | 1-10 pages/month | Manual + AI assist | Documented SOP |
| **2. Growth** | 10-50 pages/month | Semi-automated workflows | Quality gates |
| **3. Scale** | 50-200 pages/month | Automated + human QA | Specialization |
| **4. Programmatic** | 200+ pages/month | Programmatic SEO + AI | Data quality system |

**Critical Rule:** Never scale faster than your quality system can support.

---

## Phase 4: Advanced Optimization (Weeks 9-12)

### 4.1 Build Content Moats

**Priority:** 🟢 Valuable  
**Timeline:** Ongoing  
**Owner:** Content Strategy Lead  
**Dependencies:** All previous phases  
**Success Metric:** Comprehensive content library that competitors can't replicate

**Actions:**
- [ ] Identify your unique content advantages (data, access, expertise)
- [ ] Create proprietary research and testing programs
- [ ] Publish original data and case studies regularly
- [ ] Build a network of expert contributors
- [ ] Create content that only your organization can produce
- [ ] Develop topic clusters that demonstrate comprehensive expertise

**Why:** Kevin Indig: "Build content moats with AI that competitors can't easily replicate."

---

### 4.2 Implement Programmatic SEO (If Applicable)

**Priority:** 🟢 Valuable (only for sites needing 100+ unique pages)  
**Timeline:** 4-8 weeks  
**Owner:** SEO Lead + Developer  
**Dependencies:** 3.4 (scaling system in place)  
**Success Metric:** Unique, valuable pages generated at scale

**Actions:**
- [ ] Identify programmatic opportunities (location pages, product variants, use cases)
- [ ] Build structured data foundation
- [ ] Create flexible content templates with AI-variable slots
- [ ] Implement AI content generation for each unique page
- [ ] Build quality automation (uniqueness checks, readability, SEO)
- [ ] Start with a small batch (50-100 pages)
- [ ] Monitor performance before scaling further
- [ ] Ensure each page serves a genuine, unique search query

**Critical Warning:** Each page must be genuinely unique and valuable. Spun content with minor variations will be penalized.

---

### 4.3 Explore Agentic AI

**Priority:** 🟢 Valuable (future-focused)  
**Timeline:** 2-4 weeks for initial exploration  
**Owner:** Innovation Lead  
**Dependencies:** 3.3 (automated workflows)  
**Success Metric:** Pilot AI agent performing one SEO task autonomously

**Actions:**
- [ ] Research available AI agents for SEO tasks
- [ ] Identify one task for pilot (e.g., content optimization, internal linking)
- [ ] Set up the AI agent with clear parameters and quality checks
- [ ] Run pilot for 2-4 weeks
- [ ] Compare agent output vs. human output on quality and speed
- [ ] Decide whether to expand, modify, or pause agentic AI

**Why:** Mark Webster: "Agentic AI in SEO" is the next frontier — AI agents that autonomously perform SEO tasks.

---

### 4.4 Build the Feedback Loop

**Priority:** 🟡 Important  
**Timeline:** Ongoing  
**Owner:** SEO Lead  
**Dependencies:** 1.4 (tracking in place)  
**Success Metric:** Data-driven content improvements visible in metrics

**Actions:**
- [ ] Review content performance weekly
- [ ] Identify top-performing content — analyze what makes it work
- [ ] Identify underperforming content — diagnose why
- [ ] Update and enhance underperforming content
- [ ] Prune content that can't be improved
- [ ] Feed learnings back into:
  - Prompt library (refine prompts based on what works)
  - Quality gates (add criteria based on failure patterns)
  - Content briefs (improve based on performance data)
  - Workflow (optimize stages based on bottleneck data)
- [ ] Run monthly content performance reviews
- [ ] Run quarterly strategy reviews

---

## Quick-Start Checklist

If you need to start TODAY, do these 5 things first:

- [ ] **1. Document your current process** — Write down every step of how you currently produce content (1-2 hours)
- [ ] **2. Add author bios and schema markup** — E-E-A-T signals are the foundation (2-3 hours)
- [ ] **3. Create 3 core prompts** — Research, Draft, and Enhancement prompts (2-3 hours)
- [ ] **4. Produce one piece using the 5-stage workflow** — Research → Plan → Draft → Enhance → Optimize (1 day)
- [ ] **5. Add the Enhancement Gap** — Ensure the content includes something only you can provide (30 min per piece)

---

## Common Mistakes to Avoid

| ❌ Mistake | ✅ Instead |
|-----------|-----------|
| Publishing raw AI output | Always add human enhancement |
| Chasing the latest AI tool | Build the system first, then choose tools |
| Scaling before documenting | Document SOPs before increasing output |
| Ignoring E-E-A-T | Build E-E-A-T signals into every piece |
| Focusing only on top-of-funnel | Shift to mid/bottom-funnel content |
| Optimizing only for Google | Optimize for AI answer engines too |
| Skipping quality gates | Check quality at every production stage |
| Worrying about AI detection | Focus on quality and helpfulness |
| Producing commodity content | Add unique value only you can provide |
| Measuring only traffic | Track conversions, AI citations, and brand metrics |

---

## Resource Summary

### Project Research Files
| File | Purpose |
|------|---------|
| `research/report.md` | Comprehensive research report (this plan's companion) |
| `research/knowledge-base.md` | Quick-reference organized by topic |
| `research/pattern-analysis.md` | Cross-expert pattern analysis |
| `research/sources.md` | All 10 expert profiles and links |
| `research/linkedin-posts/` | Individual expert LinkedIn post analysis |
| `research/youtube-transcripts/` | Individual expert YouTube transcript analysis |

### Recommended Tools (Expert-Referenced)
| Category | Tools | Expert Source |
|----------|-------|---------------|
| **AI Writing** | ChatGPT, Claude, Gemini | All experts |
| **SEO Analysis** | Ahrefs, SEMrush, Clearscope | Multiple |
| **Automation** | Zapier, Make, n8n | Matt Wolfe |
| **Content Optimization** | Clearscope, Surfer SEO | Bernard Huang, Matt Diggity |
| **Schema Markup** | Schema.org, Google Structured Data Helper | Bernard Huang |
| **Performance Tracking** | GSC, GA4, Ahrefs | All experts |
| **AI Citation Monitoring** | Manual checks, brand monitoring tools | Bernard Huang |

---

*This action plan is based on research from 10 leading SEO/AI experts. For the full analysis and reasoning behind each recommendation, see `research/report.md`. For a quick-reference version, see `research/knowledge-base.md`.*
