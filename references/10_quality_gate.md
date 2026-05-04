# 10 Quality Gate

> Pre-publish quality gate. Every page must pass before publication.
> This file is the verification layer: 09_compliance_hardlines.md (law layer) → quality framework → this checklist (verification) → publish.

## Pre-Publish Checklist

### Compliance (from 09_compliance_hardlines.md)

1. [ ] Does this page target a distinct search intent not already covered by an existing page?
2. [ ] Does the topic fall within the site's defined topic scope? (semantic overlap ≥ 40% with core topics)
3. [ ] If YMYL: author byline + source citations + risk disclosure — all three present?
4. [ ] No consecutive pages share the same section-title pattern?
5. [ ] Helpful Content self-assessment: all 5 questions pass?

### Content Quality

6. [ ] One clear primary intent per page?
7. [ ] Core answer visible within first 100 words (no scrolling needed)?
8. [ ] H1 → H2 → H3 hierarchy clean, no level skipping?
9. [ ] At least one structured element (table, step list, checklist, comparison)?
10. [ ] FAQ module present (minimum 3 questions)?
11. [ ] Every key claim has a source citation or is marked as editorial opinion?
12. [ ] Risks and limitations stated before the reader takes action?
13. [ ] Page provides information gain over competing pages?

### Data & Citation Quality

14. [ ] Key judgments supported by specific numbers (not "high/low/faster")?
15. [ ] Sources cited with name, year, and link where possible?
16. [ ] Long articles (>1500 words) have ≥ 3 verifiable sources?
17. [ ] Data timestamps present? Outdated data flagged?
18. [ ] Standard citation format used: "According to [institution]'s [year] [research], [finding]"

### Extractability & GEO

19. [ ] Core answers at paragraph openings (not buried at end)?
20. [ ] Question-style H2 headings used where appropriate?
21. [ ] Content has self-contained 30-60 word extractable paragraphs?
22. [ ] Tables/checklists used where topic fits (not pure paragraphs everywhere)?
23. [ ] Visual break every 300-400 words (table/checklist/bold/blockquote)?

### Trust Signals

24. [ ] Author byline visible on page?
25. [ ] Schema author field includes Person entity + sameAs?
26. [ ] Limitations of recommendations stated?
27. [ ] dateModified visible and current?
28. [ ] isBasedOn/citation in schema for derived content?

### Technical SEO

29. [ ] URL slug short, semantic, contains primary keyword?
30. [ ] Meta title includes primary keyword, 55-60 chars?
31. [ ] Meta description includes secondary keyword + CTA, ~150 chars?
32. [ ] Canonical URL correct?
33. [ ] JSON-LD schema passes Google Rich Results Test?
34. [ ] Sitemap lastmod updated for this page?
35. [ ] Internal link anchors use descriptive keywords?
36. [ ] Breadcrumb matches URL hierarchy?
37. [ ] Images have alt text and width/height?
38. [ ] No misleading UI elements (fake buttons, fake login walls)?

### Anti-AI-Slop Check

39. [ ] No template-feel: reader wouldn't identify this as "template fill-in"?
40. [ ] Sentence length varies naturally (not all same rhythm)?
41. [ ] Contains natural expression, not robotic phrasing?
42. [ ] No generic sentences that could appear on any website?
43. [ ] At least one first-hand experience or unique observation?

## Red Lines (Hit Any = Cannot Publish)

- Title doesn't match content (clickbait)
- Key information missing (reader still doesn't know what to do)
- Information outdated without disclosure
- Scraping痕迹 visible (large copied sections)
- Risk deliberately hidden (only benefits, no pitfalls)
- AI template structure (multiple pages with identical structure)
- Zero information gain (pure synonym substitution)
- Semantic similarity > 30% with source content

## If Evidence Is Weak

- Narrow the claim
- Add uncertainty language
- Remove the unsupported statement
- Delay the page until better sources exist

## Post-Publish Verification

After publishing any page:

1. [ ] Verify page returns 200 status
2. [ ] Verify canonical resolves correctly
3. [ ] Verify page appears in sitemap.xml
4. [ ] Verify structured data passes Rich Results Test
5. [ ] Submit URL via IndexNow
6. [ ] Check Google Search Console for indexing errors within 48h
7. [ ] Check Bing Webmaster Tools for AI citation data within 7 days

---

### Additional Verification & Maintenance (Optional but Recommended)

- Schedule periodic re-checks for data freshness and source validity every 6–12 months.
- Maintain an audit trail showing changes, sources updated, and any removed claims.
- Include a short appendix with any assumptions and data timestamps to support long-term reliability.

### Validation Notes

- This gate should be integrated into your CMS workflow as a required step before publishing; automation can be added to flag missing items.
- For YMYL topics, ensure legal review and compliance sign-off are documented in the page metadata and publishing notes.
