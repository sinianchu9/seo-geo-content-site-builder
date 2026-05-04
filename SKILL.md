---
name: seo-geo-content-site-builder
description: Use when building a new SEO/GEO content website from scratch — from domain selection, site architecture, keyword clustering, page generation, internal linking, technical SEO, structured data, AI-search optimization, to launch planning. Applies to any topic vertical. Not for updating an existing site (use laozhou-site-update instead). Triggers include "build a content site", "create SEO website", "generate content site blueprint", "plan content architecture", "keyword to site", "SEO site from keywords".
---

# SEO/GEO Content Site Builder

Use this skill to generate a complete, launch-ready SEO/GEO content website blueprint from a set of core keywords. Output covers domain strategy, site architecture, keyword clustering, page briefs, content templates, technical SEO, structured data, AI-search optimization, internal linking, compliance guardrails, and a phased launch plan.

This skill builds **topic-authority content assets**, not keyword-stuffed page farms.

## Required Inputs

Before generating anything, collect these from the user:

| Input | Required | Description |
|-------|----------|-------------|
| `core_keywords` | Yes | List of core keywords the site targets |
| `target_language` | Yes | Content language (en, zh, ja, etc.) |
| `target_region` | Yes | Target geographic market |
| `audience` | Yes | Target user profile |
| `business_goal` | Yes | Traffic / leads / signups / downloads / ads / affiliate |
| `site_type` | No | content / tool / news / review / hybrid (default: content) |
| `risk_level` | No | normal / YMYL / high-compliance (default: normal) |
| `brand_name` | No | Brand name, if decided |
| `domain_candidates` | No | Domain name candidates, if any |

## Workflow

1. **Mandatory Research Phase** — Do NOT skip to generation. Read [04_keyword_clustering.md](references/04_keyword_clustering.md) and complete:
   - Keyword clustering (semantic + intent-based)
   - Search intent classification per cluster
   - SERP page-type analysis for core keywords
   - Competitor site structure analysis
   - Official and authoritative source collection
   - Content risk assessment (YMYL / compliance)
   - GEO citation opportunity assessment

2. **Domain Strategy** — Read [02_domain_rules.md](references/02_domain_rules.md). Recommend domain type based on brand strategy, not keyword matching.

3. **Site Architecture** — Read [03_site_structure.md](references/03_site_structure.md). Generate:
   - Full site structure (6 fixed sections + keyword-derived sections)
   - URL structure
   - Page type assignments per keyword cluster
   - Navigation and breadcrumb hierarchy

4. **Page Briefs** — Read [05_content_standards.md](references/05_content_standards.md). For each planned page, output:
   - Target keyword(s) and search intent
   - Page type (homepage / pillar / landing / guide / comparison / faq / glossary / tool / blog / policy)
   - Content brief with structure, required sections, and word-count guidance
   - GEO optimization notes

5. **Internal Linking Plan** — Read [08_internal_linking.md](references/08_internal_linking.md). Build the hub-and-spoke link graph connecting pillars, clusters, FAQs, glossaries, and tools.

6. **Technical SEO Blueprint** — Read [06_technical_seo.md](references/06_technical_seo.md). Output the complete technical SEO implementation checklist covering sitemap, robots.txt, canonical, meta, structured data, breadcrumbs, 404, redirects, RSS, CWV.

7. **AI Search / GEO Configuration** — Read [07_ai_search_geo.md](references/07_ai_search_geo.md). Generate:
   - robots.txt with AI-crawler rules (OAI-SearchBot, PerplexityBot, GPTBot)
   - llms.txt content
   - IndexNow setup plan
   - Bing Webmaster Tools AI Performance tracking plan

8. **Compliance Check** — Read [09_compliance_hardlines.md](references/09_compliance_hardlines.md). Verify the entire plan passes anti-spam, YMYL, and Helpful Content standards.

9. **Quality Gate** — Read [10_quality_gate.md](references/10_quality_gate.md). Run the pre-publish quality gate on every planned page.

10. **Launch Plan** — Read [12_launch_plan.md](references/12_launch_plan.md). Output the phased content plan:
    - Phase 1: 15-25 high-quality pages
    - Phase 2: Expand to 50-80 pages
    - Phase 3: Data-driven long-tail expansion

## Operating Rules

- The site is a **topic authority asset**, not a keyword page farm. Every page must serve a real user need.
- Never generate pages whose only purpose is to capture a keyword variation.
- Never create fake functionality, fake reviews, fake author credentials, or misleading structured data.
- YMYL topics (finance, health, safety, law) require enhanced E-E-A-T signals — author entity, source citations, risk disclosures, and reviewer credentials.
- Content must be simultaneously optimized for: (1) traditional search ranking, (2) Google AI Overviews / AI Mode discoverability, (3) Bing/Copilot/ChatGPT AI citation opportunity, (4) real human reading and action.
- The 15-step content production workflow in [11_content_workflow.md](references/11_content_workflow.md) must be followed — never skip from keywords directly to content generation.

## Anti-Patterns (Hard Blocks)

- Keyword stuffing, hidden text, cloaking, doorway pages
- Expired domain abuse for unrelated content
- Bulk low-value page generation (scaled content abuse)
- Scraped or lightly rewritten content without information gain
- Fake reviews, fake authors, fake functionality
- Cross-linking between multiple low-quality sites
- Synonym-based page splitting (same intent, different keyword = one page, not multiple)

## Output Deliverables

Every skill invocation must produce:

1. Domain recommendation with rationale
2. Site positioning statement
3. Full section/category structure
4. URL structure map
5. First-batch page list (15-25 pages)
6. Per-page target keywords and search intent
7. Per-page content brief
8. Internal linking strategy (hub-spoke graph)
9. Technical SEO checklist
10. Structured data plan
11. GEO optimization checklist
12. 30-day content publishing schedule
13. 90-day iteration plan
14. Launch verification checklist

## References

- [01_role_and_architecture.md](references/01_role_and_architecture.md) — Role, goals, architecture principles
- [02_domain_rules.md](references/02_domain_rules.md) — Domain selection and handling
- [03_site_structure.md](references/03_site_structure.md) — Site structure, URL rules, page types
- [04_keyword_clustering.md](references/04_keyword_clustering.md) — Keyword clustering and content mapping
- [05_content_standards.md](references/05_content_standards.md) — Content rules per page type, GEO writing
- [06_technical_seo.md](references/06_technical_seo.md) — Technical SEO, structured data, sitemap/robots
- [07_ai_search_geo.md](references/07_ai_search_geo.md) — AI search/GEO: robots.txt, llms.txt, IndexNow, Bing AI
- [08_internal_linking.md](references/08_internal_linking.md) — Internal linking architecture
- [09_compliance_hardlines.md](references/09_compliance_hardlines.md) — Anti-spam, Google policies, YMYL
- [10_quality_gate.md](references/10_quality_gate.md) — Pre-publish quality gate and launch checklist
- [11_content_workflow.md](references/11_content_workflow.md) — 15-step content production workflow
- [12_launch_plan.md](references/12_launch_plan.md) — Phased launch plan
