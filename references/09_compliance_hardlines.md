# 09 Compliance Hardlines

> This file is the first layer of the skill system. All content must pass these hardlines before entering quality assessment.
> Rule sources: Google Spam Policies, Helpful Content System, Quality Rater Guidelines, Bing policies, Princeton GEO research.

## Anti-Spam Hard Blocks (NEVER violate)

The following practices are absolutely prohibited:

### 1. Scaled Content Abuse
- **Definition**: Generating many pages primarily to manipulate rankings, not help users
- **Source**: https://developers.google.com/search/docs/essentials/spam-policies#scaled-content-abuse
- **Rule**: Same search intent = one page. Never split identical-intent keywords across pages.
- **Rule**: Daily new page limit: 3 pages/day, 15 pages/week maximum. Simulate natural site growth.
- **Rule**: If 3 consecutive pages share the same section-title pattern, the next page MUST break the pattern.

### 2. Cloaking & Hidden Content
- **Definition**: Showing different content to search engines vs users
- **Source**: https://developers.google.com/search/docs/essentials/spam-policies#cloaking
- **Rule**: What the crawler sees = what the user sees. No hidden text, no hidden links, no CSS-hidden keyword blocks.

### 3. Doorway Pages
- **Definition**: Multiple pages created to rank for specific queries, leading users to the same destination
- **Source**: https://developers.google.com/search/docs/essentials/spam-policies#doorway-abuse
- **Rule**: One landing page per distinct intent. No multiple pages targeting slight keyword variations pointing to the same conversion goal.

### 4. Expired Domain Abuse
- **Definition**: Buying expired domains and repurposing them to manipulate rankings with unrelated content
- **Source**: https://developers.google.com/search/docs/essentials/spam-policies#expired-domain-abuse
- **Rule**: Never buy expired domains for unrelated content. A clean expired domain is acceptable ONLY if historical topic aligns with new content.

### 5. Scraping & Low-Quality Rewriting
- **Definition**: Taking content from other sites with minimal changes
- **Source**: https://developers.google.com/search/docs/essentials/spam-policies#scraping
- **Rule**: Every page must add genuine information gain. Pure synonym substitution = violation.
- **Rule**: Semantic similarity to source content must stay below 30%. 20-30% triggers rewrite cycle. Above 30% requires full reconstruction.

### 6. Keyword Stuffing
- **Definition**: Unnatural keyword repetition to manipulate rankings
- **Source**: https://developers.google.com/search/docs/essentials/spam-policies#hidden-text-and-links
- **Rule**: Write naturally. Princeton GEO research proves keyword stuffing DECREASES AI visibility by 10%.

### 7. Link Spam
- **Definition**: Creating links primarily to manipulate rankings
- **Source**: https://developers.google.com/search/docs/essentials/spam-policies#link-spam
- **Rule**: No buying/selling links for ranking. No excessive link exchanges. No paid links without proper attribution (rel=sponsored/nofollow).
- **Rule**: No cross-linking between multiple low-quality sites you own.

### 8. Misleading Structured Data
- **Definition**: Marking up content that doesn't represent the visible page content
- **Source**: https://developers.google.com/search/docs/appearance/structured-data/sd-policies
- **Rule**: Schema must match visible content. No fake reviews, fake ratings, fake author credentials.

### 9. Fake Functionality
- **Definition**: Tool pages or feature entries that don't actually work
- **Rule**: Every tool must be genuinely functional. No "premium only" dead ends, no fake login walls, no non-functional buttons.

### 10. Deceptive Content
- **Definition**: False claims, fabricated data, misleading comparisons
- **Rule**: All claims must be verifiable. All data must cite sources. All comparisons must be fair and current.

## YMYL (Your Money or Your Life) Standards

### What Triggers YMYL
Topics that could significantly impact:
- Financial decisions (purchasing, payments, investments)
- Health and safety
- Legal rights and compliance
- Personal data and privacy

### YMYL Enhanced Requirements
When content touches YMYL topics, these are MANDATORY (not optional):

| Requirement | Implementation |
|-------------|---------------|
| Author entity | Schema Person with name, url, sameAs, jobTitle, knowsAbout |
| Source citations | Every key claim references an official source |
| Risk disclosure | Risks stated BEFORE the user takes action |
| Reviewer credentials | For high-risk topics, include reviewedBy in schema |
| Update date | dateModified must be current and visible |
| Editorial policy | Public statement of content standards and update process |
| Contact information | Real contact page with email or form |

### Source: Google Quality Rater Guidelines
- https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf
- Trust is the most important E-E-A-T dimension
- YMYL pages require the highest trust signals

## Helpful Content Self-Assessment

Every page MUST pass this test before publication. Any "No" = page cannot be published:

| # | Question | Pass Standard |
|---|----------|--------------|
| 1 | Does this page solve a specific problem for a real reader? | Not created just to capture a keyword |
| 2 | Would the internet miss this information if removed? | Has genuine incremental value |
| 3 | After reading, does the user know what to do next? | Clear action guidance, not more confusion |
| 4 | Does this page include first-hand experience or unique insight? | Contains information competitors don't easily offer |
| 5 | If search engines didn't exist, would this page still be valuable? | Useful to direct visitors too |

Source: https://developers.google.com/search/docs/fundamentals/creating-helpful-content

## AI-Generated Content Policy

### Google's Official Position
- AI-generated content is NOT inherently prohibited
- Content must still meet Search Essentials and Spam Policies
- If AI is used to generate many pages without adding user value = scaled content abuse
- Disclosure of AI use is recommended when helpful to readers
- Source: https://developers.google.com/search/docs/fundamentals/using-gen-ai-content

### What This Means for Our Skill
- Content must be reviewed, verified, and enhanced by humans before publication
- AI is a tool for research, drafting, and structuring — not for unreviewed mass generation
- Every page must pass the Helpful Content self-assessment
- AI-generated content that lacks information gain = spam policy violation

## Execution Weight Matrix

| Dimension | Weight | Source |
|-----------|--------|--------|
| Information gain & deduplication | 35% | Google patent US11354342B1; Princeton GEO |
| E-E-A-T & experience signals | 25% | Google Quality Rater Guidelines |
| Structured format & extractability | 15% | Princeton GEO; AEO research |
| Site context & internal link topology | 15% | Topical Authority; Hub-Spoke architecture |
| Technical structured data & meta | 10% | Schema.org; Google Rich Results |

