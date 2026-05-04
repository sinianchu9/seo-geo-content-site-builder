# 07 AI Search / GEO (Generative Engine Optimization)

> This file covers optimization for AI-powered search systems: Google AI Overviews, Bing/Copilot, ChatGPT with browsing, Perplexity, and Claude.
> Traditional SEO gets you into the index. GEO gets you cited by AI.

## The GEO Landscape (2025-2026)

### Why GEO Matters
- Google AI Overviews appear in 40%+ of US queries (BrightEdge 2025)
- Bing Copilot processes 500M+ daily queries with citations
- ChatGPT with search sends referral traffic to cited sources
- Perplexity.ai has 15M+ monthly active users who follow citations
- AI citation ≠ traditional ranking: pages outside top-10 can be cited by AI

### AI Citation ≠ Traditional Ranking
| Dimension | Traditional SEO | AI Citation (GEO) |
|-----------|----------------|-------------------|
| Position | Top 3 = most traffic | Any position can be cited if content is extractable |
| Format | Keywords in title/meta | Structured, answer-first, self-contained paragraphs |
| Freshness | Evergreen preferred | Recency-weighted (30-180 day window depending on platform) |
| Authority | Domain authority + backlinks | Source credibility + citation-worthy structure |
| Depth | Comprehensive pages | Concise, extractable 30-60 word answer blocks |

Source: Princeton GEO research (KDD 2024, arXiv:2311.09735), Presence AI 2026 benchmark data

## AI Crawler Configuration

### robots.txt AI Crawler Rules

```txt
# === AI Crawlers ===

# OpenAI: OAI-SearchBot fetches for search results (CITE your content)
# Allow this — it drives ChatGPT search citations
User-agent: OAI-SearchBot
Allow: /

# OpenAI: GPTBot fetches for MODEL TRAINING (does NOT cite you)
# Default: Disallow. Change to Allow only if you want training exposure.
User-agent: GPTBot
Disallow: /

# OpenAI: ChatGPT-User fetches when users share links in conversations
User-agent: ChatGPT-User
Allow: /

# Perplexity: PerplexityBot fetches for search + citation
User-agent: PerplexityBot
Allow: /

# Perplexity: Perplexity-User fetches when users share links
User-agent: Perplexity-User
Allow: /

# Common Crawl (training data for many models)
User-agent: CCBot
Disallow: /

# Google: Googlebot handles AI Overviews automatically via standard crawling
# No separate AI crawler needed — Google uses the same index

# Anthropic: ClaudeBot fetches for citation in Claude.ai search
User-agent: ClaudeBot
Allow: /

# Bytespider (ByteDance/TikTok AI)
User-agent: Bytespider
Disallow: /
```

### Decision Framework: Allow vs Disallow AI Training Crawlers

| Crawler | Purpose | Default | Rationale |
|---------|---------|---------|-----------|
| OAI-SearchBot | Search results → citations | **Allow** | Drives ChatGPT search traffic |
| GPTBot | Model training | **Disallow** | No citation benefit; content used without attribution |
| PerplexityBot | Search results → citations | **Allow** | Drives Perplexity citations and referral traffic |
| ChatGPT-User | User-shared links | **Allow** | User-initiated browsing |
| ClaudeBot | Search citations | **Allow** | Drives Claude.ai search citations |
| CCBot | Common Crawl training | **Disallow** | No direct citation benefit |
| Bytespider | ByteDance training | **Disallow** | No citation benefit; potential content theft risk |

**Key principle**: Allow crawlers that CITE you. Disallow crawlers that only TRAIN on you.

### Source: OpenAI Bot Documentation
- https://platform.openai.com/docs/bots/
- OAI-SearchBot: "fetches web pages for use in search results" → Allow
- GPTBot: "crawls web pages to improve our models" → Disallow (unless you want training exposure)
- ChatGPT-User: "used by ChatGPT to browse the web" → Allow

## llms.txt — The AI-Native Site Description

### What is llms.txt
A markdown file at your site root (`https://example.com/llms.txt`) that provides a structured, machine-readable description of your site for AI systems. Think of it as robots.txt for LLMs.

### Specification
- URL: `https://example.com/llms.txt`
- Format: Markdown (plain text)
- Purpose: Help AI systems understand your site's structure, content, and purpose
- Spec: https://llmstxt.org/

### llms.txt Template

```markdown
# [Site Name]

> [One-sentence site description — what this site is, who it serves]

## Core Topics

- [Topic 1]: [Brief description]
- [Topic 2]: [Brief description]
- [Topic 3]: [Brief description]

## Key Pages

- [Page Title](/url/): [What this page covers]
- [Page Title](/url/): [What this page covers]
- [Page Title](/url/): [What this page covers]

## Content Structure

- /guides/: [Description of guide section]
- /compare/: [Description of comparison section]
- /faq/: [Description of FAQ section]
- /glossary/: [Description of glossary section]
- /tools/: [Description of tools section]
- /blog/: [Description of blog section]

## About

- Editorial Policy: [/editorial-policy/]
- Content Update Frequency: [e.g., "Guides reviewed quarterly; blog weekly"]
- Contact: [/contact/]
```

### llms.txt Rules
1. Keep under 500 lines — AI context windows are limited
2. Link to real, existing pages only — never link to planned or 404 pages
3. Update when major pages are added or structure changes
4. Include canonical URLs (with trailing slash if that's your convention)
5. Do NOT include private, admin, or noindex pages

## IndexNow — Instant Indexing

### What is IndexNow
A protocol that notifies search engines immediately when content is created, updated, or deleted — instead of waiting for crawlers to discover changes organically.

### Supported Engines
- Microsoft Bing
- Yandex
- Seznam
- Naver
- (Google does not yet support IndexNow natively, but fast discovery helps)

### Setup Requirements

1. **Generate API Key**: Create a 32+ character hexadecimal key
2. **Place key file**: Upload `https://example.com/{your-api-key}.txt` containing the key
3. **Submit URLs**: POST to `https://api.indexnow.org/IndexNow` or use any supported engine's endpoint

### Submission Format
```json
{
  "host": "example.com",
  "key": "your-api-key",
  "keyLocation": "https://example.com/your-api-key.txt",
  "urlList": [
    "https://example.com/new-page-1/",
    "https://example.com/updated-page-2/"
  ]
}
```

### When to Submit via IndexNow
- New page published → submit immediately
- Existing page significantly updated → submit
- Page deleted or URL changed → submit old URL (so engines deindex it)
- Maximum: 10,000 URLs per request

### Source: https://www.indexnow.org/

## Bing Webmaster Tools — AI Performance Tracking

### What It Tracks
Bing Webmaster Tools (2026) includes an "AI Performance" panel that shows:
- Which of your pages appear in Bing/Copilot AI-generated answers
- Click-through rates from AI citations
- Query patterns that trigger AI citations
- Comparison of traditional ranking vs AI citation position

### Setup Steps
1. Verify site ownership in Bing Webmaster Tools
2. Submit sitemap
3. Enable "AI Performance" tracking (may be in preview)
4. Monitor weekly for AI citation data

### How to Use AI Performance Data
- Pages with high AI citation rates → study their structure → replicate patterns on new pages
- Pages with high impressions but low AI citations → add more extractable content (tables, FAQ, stats)
- Queries that trigger AI answers but don't cite you → create targeted content for those queries

### Source: https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview

## GEO Content Optimization Strategies

### Research-Based Impact (Princeton GEO, KDD 2024)

| Strategy | AI Visibility Impact | Implementation | Source |
|----------|---------------------|----------------|--------|
| Add specific statistics | +41% | "130ms latency" not "low latency" | arXiv:2311.09735 |
| Cite authoritative sources | +30-40% | Name institution, year, finding | arXiv:2311.09735 |
| Quote authorities directly | +28% subjective impression | Include direct quotes from credible sources | arXiv:2311.09735 |
| Answer-first per section | 5.8x more scanning | AI reads paragraph openings 5.8x more than endings | arXiv:2311.09735 |
| FAQ sections with schema | ~2.4x citation rate | FAQPage structured data | Presence AI 2026 |
| Data-dense content | 4.1x Perplexity citation | 3+ data points per 500 words | SEOJuice 2026 |
| Combine multiple strategies | Beats single by 5.5%+ | Statistics + citations + readability together | arXiv:2311.09735 |
| Keyword stuffing | -10% (NEGATIVE) | AI uses semantic understanding | arXiv:2311.09735 |

### Platform-Specific Citation Patterns

| Platform | Most Cited Content | Freshness Window | Citation Trigger |
|----------|-------------------|-----------------|------------------|
| Google AI Overview | FAQ format, Featured Snippet style, concise definitions | ~12 months | Structured data + clear answer blocks |
| Bing/Copilot | Data-dense content, authoritative sources, comparison tables | ~6 months | Source citations + specific statistics |
| ChatGPT (search) | Structured comparisons, HowTo guides, step-by-step processes | ~180 days | Clear hierarchy + actionable steps |
| Perplexity | Real-time data, comparison tables, recent studies | ~30 days | Fresh data + source diversity |
| Claude | Comprehensive guides, analytical depth, nuanced explanations | ~90 days | Depth + balanced perspective |

### What AI Systems Actually Extract
- AI systems cite **30-60 word self-contained paragraphs**, not entire articles
- Each extractable unit must be: a complete statement, factual, not dependent on surrounding context
- Structure key statements as standalone answer blocks at paragraph openings
- Example extractable paragraph: "According to ICANN's 2025 Domain Industry Brief, 72% of new domain registrations now support cryptocurrency payment methods, up from 18% in 2022."

### GEO Content Checklist (Per Page)
- [ ] Direct answer in first 80-120 words
- [ ] Question-style H2 headings where natural
- [ ] At least one specific statistic with source
- [ ] At least one authority citation (institution + year)
- [ ] FAQ section with FAQPage schema
- [ ] Table or structured comparison where topic fits
- [ ] Self-contained 30-60 word extractable paragraphs
- [ ] No keyword stuffing (negative impact confirmed)
- [ ] datePublished and dateModified in schema and visible on page
- [ ] Author entity with credentials in schema

## Google AI Overviews Optimization

### How AI Overviews Work
- Google generates AI Overviews from its existing index (same crawl, same ranking signals)
- No separate "AI index" — your regular SEO work is the foundation
- AI Overviews prefer: concise definitions, structured lists, authoritative sources, FAQ-format content

### AI Overview Optimization Tactics
1. **Win the Featured Snippet first** — Pages that win snippets are most likely to appear in AI Overviews
2. **Structure content as direct answers** — "What is X?" → immediate 40-80 word answer
3. **Use comparison tables** — AI loves structured data it can extract
4. **Include diverse sources** — AI Overviews synthesize from multiple sources; cite yours
5. **Maintain freshness** — AI Overviews favor recent content for time-sensitive topics

### Google's Official Guidance
- AI Overviews are generated from Google's existing index
- Standard SEO best practices apply (quality, relevance, E-E-A-T)
- No special markup or protocol required for AI Overviews
- Source: https://developers.google.com/search/docs/fundamentals/creating-helpful-content

## Anti-Patterns (GEO-Specific)

### What NOT to Do for AI Visibility
1. **Don't keyword-stuff for AI** — AI uses semantic understanding; stuffing DECREASES visibility by 10%
2. **Don't create AI-specific pages** — Same content serves both human and AI readers
3. **Don't block citation crawlers** — Blocking OAI-SearchBot or PerplexityBot removes citation opportunity
4. **Don't fabricate statistics** — AI systems cross-reference claims; fabricated data will be caught
5. **Don't generate bulk thin content** — AI citation quality > quantity; one authoritative page > ten shallow ones
6. **Don't rely solely on GEO** — Traditional SEO (backlinks, authority, technical health) is still the foundation

## Monitoring & Measurement

### GEO KPIs to Track
| KPI | Tool | Target | Cadence |
|-----|------|--------|---------|
| AI citations (Bing) | Bing Webmaster Tools AI Performance | ≥ 1 page cited within 90 days | Weekly |
| AI Overview appearances | Google Search Console (query-level) | Growing trend | Monthly |
| ChatGPT referral traffic | Analytics (UTM / referrer) | Growing trend | Monthly |
| Perplexity referral traffic | Analytics (referrer) | Growing trend | Monthly |
| Featured Snippet wins | SEMrush / Ahrefs | Top 3 position growth | Monthly |
| Click-through from AI | Bing AI Performance | Monitor CTR | Weekly |

### Attribution Setup
- Add UTM parameters for AI platform testing where possible
- Monitor referrer headers: `chatgpt.com`, `perplexity.ai`, `copilot.microsoft.com`, `claude.ai`
- Set up Google Analytics segments for AI-referred traffic
