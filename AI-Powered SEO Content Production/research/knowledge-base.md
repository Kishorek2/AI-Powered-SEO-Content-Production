# Knowledge Base: AI-Powered SEO Content Production

**Purpose:** Quick-reference knowledge base organized by topic, synthesizing insights from all 10 experts.  
**Last Updated:** 2025  
**Experts:** Matt Diggity, Nathan Gotch, Julian Goldie, Lily Ray, Gael Breton, Ross Hudgens, Mark Webster, Matt Wolfe, Bernard Huang, Kevin Indig

---

## Table of Contents

1. [AI Content Creation Workflow](#1-ai-content-creation-workflow)
2. [E-E-A-T & Quality Signals](#2-e-e-a-t--quality-signals)
3. [Prompt Engineering for SEO](#3-prompt-engineering-for-seo)
4. [GEO & AI Search Optimization](#4-geo--ai-search-optimization)
5. [Programmatic SEO with AI](#5-programmatic-seo-with-ai)
6. [Content Strategy & Funnel Optimization](#6-content-strategy--funnel-optimization)
7. [AI Tools & Workflow Automation](#7-ai-tools--workflow-automation)
8. [Scaling Content Operations](#8-scaling-content-operations)
9. [Measuring & Tracking Performance](#9-measuring--tracking-performance)
10. [Risk Mitigation & Compliance](#10-risk-mitigation--compliance)
11. [Expert Quick-Reference Cards](#expert-quick-reference-cards)

---

## 1. AI Content Creation Workflow

### The Universal 5-Stage Workflow

All experts converge on a similar workflow structure:

| Stage | AI Role | Human Role | Key Output |
|-------|---------|------------|------------|
| **1. Research** | Keyword research, competitor analysis, topic clustering | Strategy, opportunity selection | Content brief |
| **2. Planning** | Outline generation, structure suggestions, intent mapping | Editorial judgment, angle selection | Content outline |
| **3. Drafting** | First draft generation, data synthesis, formatting | Expert perspective, unique insights | AI draft |
| **4. Enhancement** | Optimization suggestions, readability improvement | Experience injection, fact-checking, E-E-A-T signals | Enhanced content |
| **5. Optimization** | On-page SEO, internal linking, schema suggestions | Final review, publishing decision | Published content |

### Expert-Specific Workflow Variations

**Matt Diggity's Prompt Chaining Workflow:**
1. Research prompt → Gather and synthesize information
2. Outline prompt → Create structured content outline
3. Draft prompt → Generate content from outline
4. Enhancement prompt → Add expertise and unique value
5. Optimization prompt → SEO-optimize the final content

**Nathan Gotch's 7-Step SOP:**
1. Opportunity ID → 2. Intent Mapping → 3. AI Research → 4. AI Draft → 5. Human Enhancement → 6. Optimization → 7. Performance Tracking

**Julian Goldie's AI SEO Mastery Ladder:**
1. AI-Assisted Research → 2. AI-Powered Keyword Clustering → 3. Content Templates with AI Variables → 4. AI Drafting at Scale → 5. Quality Automation

**Matt Wolfe's Automation Hierarchy:**
1. Manual → 2. AI-Assisted → 3. Semi-Automated (workflows with human checkpoints) → 4. Fully Automated (with quality checks built in)

### Key Principles
- **Never skip the human enhancement stage** — All experts agree this is where content goes from commodity to premium
- **Document every step as an SOP** — Nathan Gotch: "A well-documented SOP with a mediocre tool outperforms ad-hoc use of the best tool"
- **Build quality gates between stages** — Ross Hudgens: Content must pass specific criteria before moving to the next stage
- **Iterate based on performance data** — All experts emphasize continuous improvement

---

## 2. E-E-A-T & Quality Signals

### What E-E-A-T Means for AI Content

| Signal | Definition | How to Build It | Key Expert |
|--------|-----------|-----------------|------------|
| **Experience** | First-hand, real-world experience | Personal stories, original testing, screenshots, videos | Lily Ray |
| **Expertise** | Deep knowledge of the subject | Author credentials, cited research, technical accuracy | Kevin Indig |
| **Authoritativeness** | Recognition as a go-to source | Backlinks, mentions, citations, media coverage | Gael Breton |
| **Trustworthiness** | Reliability and transparency | Clear sourcing, corrections policy, contact info, about page | Lily Ray |

### Building E-E-A-T Signals Systematically

**Author Entity Building (Lily Ray, Kevin Indig):**
- Create detailed author bios with verifiable credentials
- Link author profiles across all published content
- Build author presence on social media and industry platforms
- Use schema markup (Person, Organization) for machine-readable authority

**Original Research & Data (Matt Diggity, Kevin Indig):**
- Conduct proprietary testing and experiments
- Publish original data and findings
- Create case studies with verifiable outcomes
- Share methodology transparently

**Citation & Sourcing (Lily Ray, Bernard Huang):**
- Cite authoritative sources in all content
- Use proper attribution and linking
- Build relationships with cited sources
- Track when your content is cited by others

**Entity Authority (Bernard Huang):**
- Maintain consistent entity information across the web
- Build structured data around key entities
- Create content that establishes topical authority
- Monitor and improve entity recognition

### The "Experience" Signal — Critical for AI Content

Lily Ray's key insight: The added "E" (Experience) in E-E-A-T specifically targets AI content. Google explicitly looks for evidence of real-world experience that AI cannot fabricate.

**How to demonstrate experience:**
- First-hand accounts with specific, verifiable details
- Original screenshots and videos
- Testing results with methodology described
- Personal anecdotes that only come from doing the work
- Specific numbers, dates, and outcomes from real projects

### AI Detection — What the Experts Say

- **Gael Breton:** AI detection tools are unreliable — inconsistent results across tools
- **Matt Diggity:** Anti-detection is pointless — focus on making content genuinely helpful
- **Lily Ray:** Google is getting better at detecting low-quality AI content — quality is the best defense
- **Consensus:** Don't try to hide AI use; focus on content quality and E-E-A-T signals

---

## 3. Prompt Engineering for SEO

### The Prompt Framework (Matt Diggity)

**Role-Task-Context-Constraints (RTCC) Framework:**

```
[ROLE] You are an expert SEO consultant with 15 years of experience in [niche].
[TASK] Write a comprehensive guide about [topic] targeting [keyword].
[CONTEXT] This content is for [audience] who are at [funnel stage].
          The content should be [length] and include [specific elements].
[CONSTRAINTS] - Do not use generic phrases or AI-sounding language
              - Include specific examples and data points
              - Write in [tone] voice
              - Avoid [specific things to avoid]
```

### Prompt Chaining Strategy (Matt Diggity)

Instead of one big prompt, chain multiple focused prompts:

1. **Research Prompt:** "Analyze the top 10 ranking pages for [keyword] and identify common topics, structures, and gaps"
2. **Outline Prompt:** "Based on this research, create a detailed content outline with H2s, H3s, and key points for each section"
3. **Draft Prompt:** "Write section [X] of the outline following this structure and including these specific data points"
4. **Enhancement Prompt:** "Review this draft and suggest where to add personal experience, original data, and expert quotes"
5. **Optimization Prompt:** "Optimize this content for [keyword] while maintaining natural language and E-E-A-T signals"

### Expert Persona Technique (Matt Diggity)

Instruct AI to write from the perspective of a specific expert:

```
Write this content as [Expert Name], a [credentials] who has [specific experience].
Include insights from [specific projects/cases] and reference [specific data/research].
The tone should reflect [expert's communication style].
```

### Content Template Prompts (Julian Goldie)

Create reusable templates with variable slots:

```
Template: [Product] vs [Competitor] Comparison
Variables: {product_name}, {competitor_name}, {feature_list}, {pricing_data}, {use_cases}
Prompt: "Fill in this comparison template with unique, accurate information about {product_name} vs {competitor_name}..."
```

### AI-to-Humanize-AI (Nathan Gotch)

Use AI to review and improve AI content authenticity:

```
"Review this AI-generated content and identify sections that sound generic or lack authenticity.
Suggest specific additions that would make this content feel more human-written and expert-level.
Flag any claims that need verification or original data to support."
```

### Prompt Library Best Practices (Matt Wolfe)

- **Save successful prompts** — Build a personal library of tested, effective prompts
- **Version your prompts** — Track which prompt versions produce the best results
- **Test systematically** — A/B test prompt variations and measure content quality
- **Share within team** — Standardized prompts ensure consistency across content producers

---

## 4. GEO & AI Search Optimization

### What is GEO?

Generative Engine Optimization (GEO) is the practice of optimizing content to be cited and referenced by AI answer engines (ChatGPT, Perplexity, Google AI Overviews, SearchGPT, etc.).

### The GEO Framework (Bernard Huang)

| Principle | Description | Implementation |
|-----------|-------------|----------------|
| **Factual Accuracy** | AI models prioritize verifiable information | Cite sources, include data, fact-check rigorously |
| **Clear Structure** | AI models parse well-organized content | Use headings, lists, definitions, schema markup |
| **Entity Authority** | AI models trust recognized entities | Build consistent entity presence across the web |
| **Citation Tracking** | Monitor when AI models cite your content | Use AI citation tracking tools and manual checks |
| **Iterative Improvement** | Use citation data to improve strategy | Analyze which content gets cited and why |

### Optimizing for AI Overviews (Lily Ray, Matt Diggity)

**Content Structure for AI Citations:**
- Lead with clear, direct answers to common questions
- Use definition-style formatting for key concepts
- Include structured data (FAQ schema, HowTo schema)
- Create comprehensive, authoritative content on topics
- Maintain factual accuracy with proper citations

**Entity Optimization (Bernard Huang):**
- Create and maintain consistent entity information
- Use schema markup (Organization, Person, Product)
- Build entity presence across multiple platforms
- Ensure NAP (Name, Address, Phone) consistency
- Create content that reinforces entity expertise

### The Dual Strategy (Kevin Indig, Matt Diggity)

| Strategy | Target | Metrics | Approach |
|----------|--------|---------|----------|
| **Traditional SEO** | Blue-link rankings | Rankings, traffic, CTR | Keywords, backlinks, technical SEO |
| **GEO** | AI citations | AI mentions, referral traffic from AI platforms | Factual accuracy, entity authority, structured data |

Both strategies are complementary — invest in both simultaneously.

### AI Search Platforms to Monitor

- **Google AI Overviews** — Largest impact on existing search traffic
- **ChatGPT with Search** — Growing as a research tool
- **Perplexity** — AI-native search engine with citations
- **SearchGPT** — OpenAI's search product (Matt Wolfe coverage)
- **Bing Chat/Copilot** — Microsoft's AI search integration

### GEO Spam Warning (Lily Ray)

Just as link spam plagued traditional SEO, citation manipulation is emerging as a problem. Sustainable GEO requires genuine authority, not manipulation. Google and AI companies are actively fighting manipulative tactics.

---

## 5. Programmatic SEO with AI

### When Programmatic SEO Makes Sense

Programmatic SEO is appropriate when you need **100+ unique pages** built from structured data. Best use cases:

- **B2B SaaS:** Integration pages, comparison pages, use-case pages (Kevin Indig)
- **Local SEO:** Location-specific pages, service area pages (Nathan Gotch)
- **E-commerce:** Product category pages, attribute-based pages
- **Directories:** Listing pages organized by category/location

### The Programmatic Stack (Julian Goldie)

```
┌─────────────────────────────────────────┐
│         Performance Tracking             │
│    (Rankings, Traffic, Conversions)       │
├─────────────────────────────────────────┤
│         Quality Automation               │
│  (Uniqueness, Readability, SEO checks)   │
├─────────────────────────────────────────┤
│         AI Content Filling               │
│  (Generate unique content per page)      │
├─────────────────────────────────────────┤
│         Content Templates                │
│  (Flexible templates with AI variables)  │
├─────────────────────────────────────────┤
│         Data Foundation                  │
│  (Structured data for page generation)   │
└─────────────────────────────────────────┘
```

### Key Principles for Programmatic SEO

1. **Each page must be genuinely unique** — Not spun content with minor variations (Gael Breton, Lily Ray)
2. **Data quality drives content quality** — Bad data = bad pages (Julian Goldie)
3. **Templates must be flexible** — Rigid templates produce cookie-cutter content (Julian Goldie)
4. **Quality automation is essential** — Automated checks at scale (Julian Goldie)
5. **Start with a small test set** — Validate before scaling (Nathan Gotch)

### Programmatic SEO Results

Julian Goldie's experiment: **54 sites, 30,000 posts in 57 days** — demonstrates that massive scale is possible with AI, but quality control at scale remains the primary challenge.

---

## 6. Content Strategy & Funnel Optimization

### The Shifting Funnel (Nathan Gotch, Kevin Indig, Lily Ray)

| Funnel Stage | AI Vulnerability | Strategy Shift |
|-------------|-----------------|----------------|
| **Top (Awareness)** | HIGH — AI answers directly | Reduce investment; focus on brand queries |
| **Mid (Consideration)** | MEDIUM — AI summarizes but lacks depth | Increase investment; add depth and expertise |
| **Bottom (Decision)** | LOW — AI can't replicate real experience | Maximum investment; proprietary data and case studies |

### Content Types That Win in the AI Era

| Content Type | AI Resistance | Why It Works | Expert Source |
|-------------|--------------|--------------|---------------|
| **Original Research** | Very High | Only you have this data | Matt Diggity, Kevin Indig |
| **Case Studies** | Very High | Real outcomes, verifiable | Kevin Indig, Nathan Gotch |
| **Expert Interviews** | High | Unique perspectives | Lily Ray |
| **Technical Documentation** | High | Product-specific details | Kevin Indig |
| **Experience-Based Reviews** | High | First-hand evidence | Lily Ray, Gael Breton |
| **Comparison Content** | Medium | Needs real testing | Julian Goldie, Kevin Indig |
| **How-To Guides** | Low | AI can summarize these | — |
| **Definitions/Glossaries** | Very Low | AI answers directly | — |

### The Scarcity Principle (Kevin Indig)

As AI makes content abundant, unique insights and original perspectives become the scarce, valuable commodities:

- **Commodity content** (anyone/AI can produce) → Low value, declining traffic
- **Premium content** (only you can produce) → High value, growing traffic

### Revenue-First Content Strategy (Ross Hudgens)

1. Start with revenue goals → Work backward to content
2. Map content to revenue stages (not just traffic)
3. Prioritize content that directly influences purchase decisions
4. Measure content ROI, not just traffic

### Content Optimization Before Creation (Mark Webster)

1. **Audit existing content** — Identify underperforming pages with potential
2. **Optimize first** — Improve existing content before creating new
3. **Then create** — Only create new content when existing content is optimized
4. **Flywheel effect** — Optimized content funds new content creation

---

## 7. AI Tools & Workflow Automation

### Tool Categories for AI SEO

| Category | Purpose | Key Tools (Expert Mentions) |
|----------|---------|---------------------------|
| **AI Writing** | Content generation | ChatGPT, Claude, Gemini (all experts) |
| **AI Research** | Keyword & competitor analysis | ChatGPT, Perplexity, custom GPTs (Julian Goldie) |
| **AI Optimization** | On-page SEO | Surfer SEO + AI, Clearscope + AI (Matt Diggity) |
| **Workflow Automation** | Tool chaining | Zapier, Make (Matt Wolfe) |
| **AI Detection** | Content checking | Various (Gael Breton: unreliable) |
| **Citation Tracking** | GEO monitoring | Emerging tools (Bernard Huang) |
| **Content Analytics** | Performance tracking | Google Search Console, Ahrefs, SEMrush (all) |

### Workflow Automation Architecture (Matt Wolfe)

```
Trigger → AI Step 1 → Human Checkpoint → AI Step 2 → Human Checkpoint → AI Step 3 → Output
```

**Key Principles:**
- Map the workflow before you automate
- Insert human checkpoints at critical decision points
- Start with semi-automated, move to fully automated gradually
- Test each automation step independently before chaining

### The 16 GPT SEO Tools (Mark Webster)

Mark Webster's list of GPT-based SEO tools includes tools for:
- Keyword research and clustering
- Content brief generation
- On-page optimization
- Internal linking suggestions
- Schema markup generation
- Performance analysis

### Agentic AI in SEO (Mark Webster)

The next frontier: AI agents that autonomously perform SEO tasks:
- **Ideation agents** — Generate content ideas based on trends and gaps
- **Research agents** — Gather and synthesize competitive intelligence
- **Optimization agents** — Continuously monitor and improve content
- **Reporting agents** — Generate performance reports and recommendations

---

## 8. Scaling Content Operations

### The Scaling Framework

| Scale Level | Pages/Month | Approach | Key Challenge |
|------------|------------|----------|---------------|
| **Small** | 1-10 | Manual + AI assist | Consistency |
| **Medium** | 10-50 | Semi-automated workflows | Quality control |
| **Large** | 50-200 | Automated workflows + human QA | Team coordination |
| **Programmatic** | 200+ | Programmatic SEO + AI | Uniqueness at scale |

### Quality at Scale (Ross Hudgens)

Siege Media's model for scaling content operations:
1. **Specialization** — Specialists outperform generalists at each stage
2. **Content briefs** — Detailed briefs ensure consistency
3. **Quality gates** — Checkpoints at every production stage
4. **Feedback loops** — Writer performance data feeds back into training
5. **Process documentation** — Every step documented as an SOP

### The Content Team Structure

| Role | AI Augmentation | Human Responsibility |
|------|----------------|---------------------|
| **Strategist** | AI-powered research and analysis | Strategy, editorial direction |
| **Researcher** | AI research and data synthesis | Verification, unique data |
| **Writer** | AI drafting and optimization | Enhancement, experience, E-E-A-T |
| **Editor** | AI-assisted review | Quality control, final approval |
| **SEO Specialist** | AI optimization tools | Technical SEO, strategy |

### Scaling Pitfalls to Avoid

1. **Quality collapse** — Scaling too fast without quality gates (Gael Breton)
2. **Commodity content** — Mass-producing thin AI pages (Lily Ray)
3. **Process gaps** — Undocumented steps lead to inconsistency (Nathan Gotch)
4. **Tool dependency** — Relying on one tool that changes or fails (Matt Wolfe)
5. **Ignoring data** — Not measuring what works and what doesn't (all experts)

---

## 9. Measuring & Tracking Performance

### Traditional SEO Metrics (Still Important)

| Metric | Tool | Frequency | Expert Emphasis |
|--------|------|-----------|-----------------|
| **Rankings** | Ahrefs, SEMrush, GSC | Weekly | All |
| **Organic Traffic** | Google Analytics, GSC | Weekly | All |
| **Click-Through Rate** | GSC | Monthly | Matt Diggity |
| **Conversions** | GA, CRM | Weekly | Kevin Indig, Nathan Gotch |
| **Backlinks** | Ahrefs, Moz | Monthly | Matt Diggity |

### New AI-Era Metrics

| Metric | Description | How to Track | Expert Source |
|--------|-------------|-------------|---------------|
| **AI Citations** | How often AI models cite your content | Manual checks, emerging tools | Bernard Huang |
| **AI Referral Traffic** | Traffic from AI platforms | Analytics referral data | Matt Diggity |
| **Brand Mentions in AI** | When AI mentions your brand | Manual prompting, monitoring | Kevin Indig |
| **Information Gain** | Unique value added beyond existing content | Content analysis tools | Bernard Huang |
| **Content Velocity** | Publishing frequency and consistency | Content calendar tracking | Mark Webster |
| **Enhancement Ratio** | Human-added value vs. AI base content | Qualitative review | Gael Breton |

### The Measurement Framework

1. **Track both traditional and AI-era metrics** — Don't abandon old metrics; add new ones
2. **Measure content ROI, not just traffic** — Connect content to revenue (Ross Hudgens)
3. **A/B test AI vs. human content** — Compare performance systematically (Matt Diggity)
4. **Monitor AI platform changes** — AI search is evolving rapidly (Lily Ray)
5. **Document everything** — Build a data-driven feedback loop (Nathan Gotch)

---

## 10. Risk Mitigation & Compliance

### Key Risks in AI-Powered SEO

| Risk | Severity | Mitigation | Expert Source |
|------|----------|------------|---------------|
| **Google Penalty** | High | E-E-A-T signals, human enhancement, quality content | Lily Ray, Gael Breton |
| **AI Detection** | Medium | Focus on quality, not hiding AI use | Gael Breton |
| **Content Quality Decline** | High | Quality gates, human review, SOPs | Ross Hudgens, Nathan Gotch |
| **Factual Errors** | High | Fact-checking, expert review, citations | Kevin Indig, Lily Ray |
| **GEO Spam Penalty** | Medium | Genuine authority, not manipulation | Lily Ray |
| **Tool Dependency** | Medium | Diversify tools, document processes | Matt Wolfe |
| **Scalability Issues** | Medium | Build systems before scaling | Nathan Gotch |

### Google's Stance on AI Content

- **Official position:** Google doesn't penalize AI content specifically; it penalizes low-quality content regardless of how it's created
- **Helpful Content Update:** Targets content created primarily for search engines, not people — applies to both human and AI content
- **E-E-A-T focus:** Content must demonstrate genuine experience, expertise, authoritativeness, and trustworthiness
- **Transparency:** Being open about AI use while demonstrating human oversight builds trust

### Compliance Checklist

- [ ] All AI-generated content reviewed by human expert before publishing
- [ ] Author bios and credentials are accurate and verifiable
- [ ] Original data and experience are included in content
- [ ] Sources are properly cited and attributed
- [ ] Schema markup is implemented correctly
- [ ] Content is fact-checked for accuracy
- [ ] AI use is transparent where appropriate
- [ ] Quality gates are in place at each production stage
- [ ] Performance is tracked and content is iterated based on data
- [ ] Content provides genuine value beyond what AI can generate alone

---

## Expert Quick-Reference Cards

### Matt Diggity — The Empiricist
- **Focus:** Testing, experimentation, prompt engineering
- **Key Concept:** Prompt chaining (research → outline → draft → enhance)
- **Best Quote:** "Human + AI > Either Alone"
- **Go-To For:** Practical, tested tactics; prompt engineering; AI content experiments

### Nathan Gotch — The Systems Builder
- **Focus:** SOPs, systems, lead generation SEO
- **Key Concept:** 7-Step SOP Framework; Systems over tools
- **Best Quote:** "A well-documented SOP with a mediocre tool outperforms ad-hoc use of the best tool"
- **Go-To For:** Building repeatable systems; lead gen SEO; process documentation

### Julian Goldie — The Scale Optimizer
- **Focus:** Programmatic SEO, scaling, speed
- **Key Concept:** AI SEO Mastery Ladder; 24-hour ranking framework
- **Best Quote:** "Programmatic > Manual at Scale"
- **Go-To For:** Scaling to hundreds of pages; programmatic SEO; speed strategies

### Lily Ray — The Quality Advocate
- **Focus:** E-E-A-T, Google algorithm analysis, AI content quality
- **Key Concept:** "E-E-A-T is the Great Filter"; "AI slop is the new spam"
- **Best Quote:** "Experience cannot be faked"
- **Go-To For:** Understanding Google's quality frameworks; avoiding penalties; E-E-A-T strategy

### Gael Breton — The Realist
- **Focus:** Authority building, cutting through hype
- **Key Concept:** The Enhancement Gap; commodity content problem
- **Best Quote:** "Most AI SEO claims are overhyped"
- **Go-To For:** Avoiding hype-driven mistakes; building sustainable authority; realistic AI assessment

### Ross Hudgens — The Operations Expert
- **Focus:** Content operations, revenue-driven content
- **Key Concept:** Revenue-first content strategy; quality gates
- **Best Quote:** "Process design > tool selection"
- **Go-To For:** Building content operations; connecting content to revenue; quality at scale

### Mark Webster — The Growth Strategist
- **Focus:** Content optimization, growth flywheel
- **Key Concept:** Optimize before you create; growth flywheel
- **Best Quote:** "Systems enable growth"
- **Go-To For:** Maximizing existing content ROI; growth strategy; agentic AI

### Matt Wolfe — The Workflow Architect
- **Focus:** AI tool workflows, automation
- **Key Concept:** Workflows > tools; automation hierarchy
- **Best Quote:** "Map before you automate"
- **Go-To For:** Building automated pipelines; tool selection; workflow design

### Bernard Huang — The GEO Pioneer
- **Focus:** Generative Engine Optimization, AI search
- **Key Concept:** Citation is the new ranking; entity authority is the new domain authority
- **Best Quote:** "GEO is the future"
- **Go-To For:** Preparing for AI answer engines; citation tracking; entity optimization

### Kevin Indig — The B2B Strategist
- **Focus:** B2B SaaS SEO, content moats
- **Key Concept:** Scarcity principle; content moat; hybrid SEO+GEO
- **Best Quote:** "SEO is the highest-ROI B2B channel"
- **Go-To For:** B2B SEO strategy; content moats; revenue-driven content; SGE preparation

---

*This knowledge base synthesizes insights from 30+ YouTube videos and 30 LinkedIn posts across 10 SEO/AI experts. For detailed source material, see the individual expert files in `research/youtube-transcripts/` and `research/linkedin-posts/`.*
