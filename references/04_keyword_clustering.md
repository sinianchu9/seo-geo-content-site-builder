# 04 Keyword Clustering And Content Mapping

## Why Clustering Before Page Creation

Never take a keyword list and mechanically create one page per keyword. Keywords must be clustered by search intent and semantic similarity first, then mapped to page types. Without clustering, you get:
- Cannibalization: multiple pages competing for the same intent
- Thin pages: keywords that should be sections of one page
- Gaps: important user questions that no single keyword reveals

## Clustering Methodology

### Step 1: Build the Keyword Universe
Collect keywords from:
- User-provided core keywords
- Google Keyword Planner / Ahrefs / SEMrush expansion
- Google Autocomplete and "People Also Ask"
- Competitor analysis (what keywords do top-ranking sites cover?)
- Forum/Reddit/Quora questions in the niche

### Step 2: Semantic Pre-Clustering
Group keywords by meaning similarity:
- Use embedding-based similarity (SBERT, Word2Vec) or manual grouping
- Keywords sharing the same core entity/action → same cluster
- Example: "buy domain USDT", "purchase domain tether", "USDT domain registration" → one cluster

### Step 3: SERP-Based Validation
For representative keywords in each cluster, check:
- Do they share overlapping top-10 results? (Jaccard similarity > 0.3 → likely same intent)
- What page types rank? (guides, landing pages, comparisons, FAQs?)
- Are there Featured Snippets, PAA boxes, or AI Overviews?
- SERP overlap confirms clusters; no overlap → split into separate clusters

### Step 4: Intent Classification
For each confirmed cluster, assign a primary intent:

| Intent | Signals | Typical Page Type |
|--------|---------|-------------------|
| Informational | "what is", "how to", "guide", no purchase language | Guide page, Glossary |
| Navigational | Brand names, specific product/site names | Homepage, Landing page |
| Commercial Investigation | "best", "compare", "vs", "review", "top" | Comparison page, Landing page |
| Transactional | "buy", "price", "sign up", "register", "order" | Landing page, Tool page |
| Risk/Concern | "safe", "legal", "risk", "scam", "legit" | FAQ page, Guide page |
| Definition | "what is X", "X meaning", "X definition" | Glossary page |

Sub-intents to track:
- How-to vs. overview within Informational
- Local/geo-modified variants
- Brand vs. non-brand navigational
- Comparison vs. best-of within Commercial Investigation

### Step 5: Map Clusters to Page Types
| Cluster Intent | → Page Type | URL Pattern |
|---------------|-------------|-------------|
| Transactional | keyword_landing_page | /{keyword-slug}/ |
| Tutorial/Process | guide_page | /guides/{keyword-slug}/ |
| Comparison | comparison_page | /compare/{keyword-slug}/ |
| Question/FAQ | faq_page | /faq/{keyword-slug}/ |
| Definition | glossary_page | /glossary/{keyword-slug}/ |
| Utility/Calculation | tool_page | /tools/{keyword-slug}/ |
| Trending/News | blog_post | /blog/{keyword-slug}/ |

### Step 6: Assign Primary and Secondary Keywords
Each page gets:
- 1 primary keyword (the main target)
- 2-5 secondary keywords (related terms covered within the same page)
- All keywords in the same cluster sharing the same intent → ONE page

### Step 7: Identify Gaps
Compare your keyword map against:
- Competitor coverage (what do they have that you don't?)
- PAA questions (what questions exist that no page answers?)
- AI citation patterns (Bing AI Performance data if available)

## Clustering Quality Rules
- **Same intent = one page** — Two keywords answering the same user question must share one page
- **Different intent = separate pages** — "buy domain USDT" (transactional) vs "is USDT domain safe" (risk) = different pages
- **Minimum cluster size = 1** — A single high-value keyword can justify its own page
- **Maximum cluster size = 8-12** — Beyond this, consider splitting into pillar + clusters
- **No orphan clusters** — Every cluster must connect to at least one pillar page

## Output Format
For each cluster, output:
```
Cluster ID: C01
Cluster Name: "USDT Domain Purchase"
Primary Intent: Transactional
Primary Keyword: "buy domain with USDT"
Secondary Keywords: ["purchase domain tether", "USDT domain registration", "crypto domain payment"]
Page Type: keyword_landing_page
URL: /buy-domain-with-usdt/
Parent Pillar: P01 (if applicable)
Related Clusters: C02 (Safety), C03 (Comparison)
```

## Sources
- Keyword clustering methods: ContentGecko semantic vs SERP clustering (https://contentgecko.io/kb/keyword-research/semantic-vs-serp-clustering/)
- SERP overlap approach: Aubrey Yung SERP overlap analysis (https://aubreyyung.com/serp-overlap/)
- Topic cluster architecture: Moz pillar content model, Semrush keyword mapping (https://semrush.com/blog/keyword-mapping)
- Intent taxonomy: Google Search Quality Rater Guidelines, Search Engine Land intent signals (https://searchengineland.com/types-of-data-that-should-be-on-your-keyword-clustering-wish-list-428506)
- Open-source tools: SERP-Clustering (https://github.com/MarcoGiordano96/SERP-Clustering), KeyBERT (https://github.com/MaartenGr/KeyBERT)
