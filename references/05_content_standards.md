# 05 Content Standards

## Universal Content Rules (Every Page)

Every content page on the site must include:

1. **One unique H1** — Directly matches the primary search intent
2. **Direct answer in first 80-120 words** — Readers and crawlers get the answer immediately
3. **Clear H2/H3 hierarchy** — No skipping levels. Use question-style H2s where natural
4. **At least one structured element** — Table, step list, checklist, comparison, or definition block
5. **FAQ module** — Minimum 3 questions per page (important pages: 5-8 questions)
6. **Relevant internal links** — 2-5 in-body links + 1 related content module
7. **Update timestamp** — datePublished and dateModified visible and in schema
8. **Author/editor information** — Visible byline + schema Person entity
9. **Source citations** — Key claims must reference official sources, studies, or first-party data
10. **Next action entry point** — Reader must know what to do next after reading

## Content Standards by Page Type

### Homepage (homepage)
- H1: One sentence around the core topic
- Core keyword scenario entry points (3-5 cards/links)
- Main guide entries (3-5)
- Popular FAQ entries (3-5)
- Tool entries (1-3)
- Latest articles (3-5)
- Editorial principle / update frequency statement
- Schema: WebSite, Organization, SearchAction

### Keyword Landing Page (keyword_landing_page)
- H1: Exact match to primary search intent
- Opening 80-120 words: direct answer
- Applicable audience
- Complete process/workflow
- Cost / time / risk summary
- Common pitfalls
- Alternatives
- FAQ (3-5 questions)
- Related guides
- Update time + author/reviewer
- Schema: Article, FAQPage

### Guide Page (guide_page)
- H1: Question-style or "How to" format
- When this guide is relevant
- Prerequisites/preparation
- Step-by-step process (use HowTo schema)
- Common failure reasons
- Safety/quality advice
- FAQ
- Schema: Article, HowTo, FAQPage

### Comparison Page (comparison_page)
- H1: "X vs Y" or "Best X for Y" format
- Side-by-side comparison table (price, speed, privacy, risk, pros/cons)
- "Who should choose X" / "Who should choose Y"
- Clear conclusion with recommendation
- FAQ
- Schema: Article, FAQPage
- AI systems love structured comparisons — most extractable page type

### FAQ Page (faq_page)
- H1: The specific question
- First 40-80 words: direct answer
- Expanded explanation after direct answer
- Must show update time
- Must NOT fabricate legal, financial, or platform-policy conclusions
- One question per URL for important questions; minor questions can share /faq/ index
- Schema: FAQPage

### Glossary Page (glossary_page)
- H1: Term name
- Clear definition (1-2 sentences)
- Relationship to the site's core topic
- Common misconceptions
- Related questions (links to FAQ pages)
- Related guides (links to guide pages)
- Schema: Article, DefinedTerm

### Tool Page (tool_page)
- H1: Tool name + purpose
- Tool must be genuinely functional — no fake buttons, no "premium only" dead ends
- Brief explanation of what the tool does
- How to use it
- FAQ
- Schema: WebApplication, FAQPage

### Blog Post (blog_post)
- H1: Topic-specific, not generic
- Timely content with clear angle
- Links back to relevant pillar/landing pages
- Schema: Article, BreadcrumbList

## GEO Writing Rules

Based on Princeton GEO research (KDD 2024, arXiv:2311.09735) and industry testing:

| Strategy | AI Visibility Impact | Implementation |
|----------|---------------------|----------------|
| Add specific statistics | +41% (strongest single strategy) | "130ms latency" not "low latency" |
| Cite sources | +30-40% | Name the institution, year, finding |
| Quote authorities | +28% subjective impression | Include direct quotes from credible sources |
| Structure for extraction | High | Tables, checklists, step lists > pure paragraphs |
| Answer-first per section | AI scans paragraph openings 5.8x more | Put core answer first, expand after |
| FAQ sections | ~2.4x citation rate (Presence AI 2026) | Include FAQPage schema |
| Combine strategies | Beats any single strategy by 5.5%+ | Statistics + citations + readability together |
| Keyword stuffing | -10% (NEGATIVE) | AI uses semantic understanding, not keyword matching |

### What AI Systems Extract
AI systems cite 30-60 word self-contained paragraphs, not entire articles. Structure content so key statements work as standalone extractable units.

### Platform Citation Preferences
| Platform | Most Cited Content | Freshness Window |
|----------|-------------------|-----------------|
| Perplexity | Data-dense, comparison tables, real-time info | ~30 days |
| ChatGPT | Structured comparisons, HowTo guides | ~180 days |
| Google AI Overview | FAQ format, Featured Snippet style | ~12 months |
| Claude | Comprehensive guides, analytical depth | ~90 days |

