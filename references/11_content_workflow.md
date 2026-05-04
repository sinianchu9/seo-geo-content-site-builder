# 11 Content Production Workflow

> The 15-step workflow from keywords to published content. Never skip steps. Never go directly from keywords to content generation.

## Workflow Steps

### Step 1: Input Keywords
- Receive core keyword list from user
- Clarify target language, region, audience, business goal
- Document risk level (normal / YMYL / high-compliance)

### Step 2: Keyword Clustering
- Group keywords by semantic similarity and search intent
- Method: semantic embedding similarity + SERP overlap validation
- Output: cluster list with intent classification
- See [04_keyword_clustering.md](04_keyword_clustering.md)

### Step 3: Search Intent Classification
- For each cluster, determine primary intent:
  - Informational / Navigational / Commercial Investigation / Transactional / Risk-Concern / Definition
- Sub-classify where needed (how-to vs overview, local intent, brand vs non-brand)
- Map intent → page type

### Step 4: Generate Site Map
- Full site structure with 6 fixed sections + keyword-derived sections
- URL patterns for each section
- Page count estimate per section
- See [03_site_structure.md](03_site_structure.md)

### Step 5: Page Priority Ranking
- Rank pages by business impact × search opportunity × content feasibility
- Phase 1 pages: 15-25 highest priority
- Phase 2 pages: expansion to 50-80
- Phase 3 pages: data-driven long-tail

### Step 6: Generate Page Briefs
- For each page: target keyword, intent, page type, content outline, word count guidance, required sections, GEO notes
- Output as structured document (not just a title)
- See [05_content_standards.md](05_content_standards.md)

### Step 7: Source Collection
- Collect official sources, first-party documentation, authoritative references
- Identify competitor pages and their structure
- Document source URLs, authors, dates
- See [09_compliance_hardlines.md](09_compliance_hardlines.md) for citation standards

### Step 8: Draft Content
- Write based on brief + sources
- Follow content standards per page type
- Include FAQ module, structured elements, citations
- This is a DRAFT — not final until quality gate passes

### Step 9: SEO/GEO Review
- Check: direct answer in first 100 words?
- Check: question-style H2s where appropriate?
- Check: tables, step lists, checklists used?
- Check: statistics and citations present?
- Check: internal links to related pages?
- See [05_content_standards.md](05_content_standards.md) GEO writing rules

### Step 10: Fact Verification
- Every key claim verified against source
- Every number checked for accuracy and currency
- Every policy reference checked for latest version
- If unverifiable: narrow claim, add uncertainty, or remove

### Step 11: Internal Link Completion
- Every page has ≥ 2 in-body internal links
- Every cluster page links to its pillar
- Every FAQ links to its corresponding guide
- No orphan pages
- See [08_internal_linking.md](08_internal_linking.md)

### Step 12: Structured Data Generation
- Generate JSON-LD for the page (Article, FAQPage, HowTo, etc.)
- Verify schema matches visible page content
- Verify BreadcrumbList matches URL hierarchy
- Test with Google Rich Results Test
- See [06_technical_seo.md](06_technical_seo.md)

### Step 13: Quality Gate
- Run full pre-publish checklist from [10_quality_gate.md](10_quality_gate.md)
- Any red line hit = cannot publish, must fix first
- Document any "should improve" items for future updates

### Step 14: Publish
- Deploy page to production
- Verify 200 status, canonical, sitemap inclusion
- Generate/update llms.txt if major pages added

### Step 15: Post-Publish Actions
- Submit URL via IndexNow
- Monitor Google Search Console for indexing within 48h
- Monitor Bing Webmaster Tools for indexing within 7 days
- Schedule content review date (based on topic volatility)
- Feed data back into keyword clustering for Phase 2/3

---

### 16: Internal Validation & Quality Assurance (Template)
- Run a lightweight QA pass focused on accessibility and readability
- Check for mobile rendering sanity and basic cross-browser checks
- Confirm internal navigation remains intact after edits

### 17: Localization & GEO Readiness (If Applicable)
- Identify local intent and region-specific tweaks
- Prepare translated variants or regional dialect notes for future rollout
- Validate local citations and region-specific data accuracy

### 18: Content Governance & Audit Trail
- Record author, revision history, and sources per page
- Archive prior versions for compliance and rollback
- Ensure confidentiality and licensing checks where needed

## Anti-Pattern: Documentation-Heavy Freeze

- Do not over-document content creation to the point of delaying publish without added value.
- Always pair documentation with actual content draft and verifications.

---

## References & Artifacts
- Brief templates for Page Briefs, Source Collection, and Draft Content can be generated from [05_content_standards.md](05_content_standards.md).
- See [04_keyword_clustering.md](04_keyword_clustering.md) for clustering methodologies.
- See [08_internal_linking.md](08_internal_linking.md) for linking requirements.
