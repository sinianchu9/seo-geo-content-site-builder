# 03 Site Structure

## Full Site Structure
```
/ 
├── Homepage
├── Core keyword landing pages
│   ├── /buy-domain-with-usdt/
│   ├── /crypto-domain-registration/
│   └── /domain-name-payment-usdt/
├── Guide Center
│   ├── /guides/
│   ├── /guides/how-to-buy-domain-with-usdt/
│   └── /guides/crypto-domain-payment-process/
├── Comparison Center
│   ├── /compare/
│   ├── /compare/usdt-vs-credit-card-domain-payment/
│   └── /compare/crypto-domain-registrars/
├── FAQ Hub
│   ├── /faq/
│   ├── /faq/is-it-safe-to-buy-domain-with-usdt/
│   └── /faq/can-i-register-domain-anonymously/
├── Glossary
│   ├── /glossary/
│   ├── /glossary/usdt/
│   └── /glossary/domain-privacy/
├── Tools / Resources
│   ├── /tools/
│   ├── /tools/domain-cost-calculator/
│   └── /tools/domain-checklist/
├── Blog / Industry Updates
│   ├── /blog/
│   └── /blog/...
├── About Us
├── Contact
├── Editorial Policy
├── Privacy Policy
└── robots.txt / sitemap.xml / llms.txt
```

> 说明：以上结构以扁平化、主题聚焦为核心，确保爬虫易于发现且便于AI抽取。 (结构设计强调聚焦与可扩展性)

## Structure Logic
| Section | SEO/GEO Purpose |
|---------|----------------|
| Homepage | Establish topic positioning and entity identity |
| Core landing pages | Capture primary keyword intent |
| Guide Center | Solve complete user workflows (long-form) |
| Comparison Center | Capture commercial investigation intent; AI systems love structured comparisons |
| FAQ Hub | Capture long-tail questions; highest AI citation rate (FAQPage schema ~2.4x) |
| Glossary | Build entity network and topical authority |
| Tools | Increase dwell time and natural backlink opportunities |
| Blog | Continuous freshness signal; capture trending queries |
| Trust pages | E-E-A-T compliance and regulatory transparency |

注：该逻辑表明确保内容生态的系统性与可维护性。 (站点地图的层级与链接策略有助于SEO与用户体验)

## Page Type Definitions
| Page Type | Code | Typical Word Count | Schema |
|-----------|------|--------------------|--------|
| Homepage | homepage | 800-1500 | WebSite, Organization, SearchAction |
| Pillar page | pillar_page | 3000-5000 | Article, BreadcrumbList |
| Keyword landing page | keyword_landing_page | 1500-2500 | Article, FAQPage |
| Guide page | guide_page | 2500-4500 | Article, HowTo, FAQPage |
| Comparison page | comparison_page | 1500-3000 | Article, FAQPage |
| FAQ page | faq_page | 500-1500 | FAQPage |
| Glossary page | glossary_page | 300-800 | Article, DefinedTerm |
| Tool page | tool_page | 500-2000 | WebApplication, FAQPage |
| Blog post | blog_post | 1000-2500 | Article, BreadcrumbList |
| Policy page | policy_page | 300-800 | (no schema needed) |

注：页面类型定义帮助保持主题聚焦并确保结构化数据一致性。 (为AI与人类读者同时优化)

## URL Rules
1. URLs must be short, stable, readable, and topic-expressive
2. Use lowercase English with hyphens
3. One URL = one clear search intent
4. Never use meaningless ID URLs (/post?id=123)
5. Never frequently change published URLs
6. Every page must have a canonical URL
7. Good: /guides/how-to-buy-domain-with-usdt/
8. Bad: /2026/05/03/article-887236, /usdt-usdt-usdt-buy-domain-cheap-best/

注：URL设计以可读性和稳定性为核心，确保长期可维护性和AI友好性。 (URL不可频繁变更)

## Fixed Sections (6 recommended, 5-8 maximum)
1. Guide Center
2. Comparison Center
3. FAQ Hub
4. Glossary
5. Tools / Templates / Checklists
6. Blog / Industry Updates

Too many sections dilute topic focus and risk generating thin pages.

注：推荐固定6大区域，防止分散权威性与深度。 (结构聚焦有助于提升主题权威)

## Keyword-Derived Sections
Don't make each keyword a section. Instead, cluster keywords by intent first:
| Intent Type | Section Assignment |
|-------------|-------------------|
| Transactional | Core landing pages |
| Tutorial/Process | Guide Center |
| Comparison/Evaluation | Comparison Center |
| Risk/Safety concerns | FAQ Hub |
| Definition/Understanding | Glossary |
| Alternative options | Comparison Center or Guide Center |

See [04_keyword_clustering.md](04_keyword_clustering.md) for clustering methodology.

