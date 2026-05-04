# 08 Internal Linking Architecture

## Core Principle

Internal links are the connective tissue of topic authority. They tell search engines and AI systems which pages are related, which pages are most important, and how topics connect. Every page must be reachable through multiple link paths — no orphan pages.

## Hub-and-Spoke (Pillar-Cluster) Model

### Architecture
```
                    ┌─────────────────┐
                    │   PILLAR PAGE    │
                    │ (Topic Hub)      │
                    └────────┬────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
     ┌──────▼──────┐  ┌──────▼──────┐  ┌──────▼──────┐
     │ CLUSTER 1   │  │ CLUSTER 2   │  │ CLUSTER 3   │
     │ (Spoke)     │  │ (Spoke)     │  │ (Spoke)     │
     └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
            │                │                │
            └────────────────┼────────────────┘
                             │
                     Cross-cluster links
```

### Link Direction Rules
| From | To | Purpose |
|------|----|---------|
| Homepage | All pillar pages | Establish site topic map |
| Pillar page | All its cluster pages | Distribute authority to depth pages |
| Cluster page | Its parent pillar | Send authority back up |
| Cluster page | Related cluster pages | Build topic coherence |
| Guide page | Related FAQ pages | Answer specific questions |
| FAQ page | Corresponding guide page | Direct to deeper information |
| Glossary page | Corresponding guide/FAQ | Contextualize terms |
| Blog post | Relevant pillar/landing pages | Freshness signal + authority flow |
| Tool page | Related guide pages | Usage context |

### Minimum Link Requirements Per Page
| Link Type | Minimum | Notes |
|-----------|---------|-------|
| Navigation entry | 1 | Main nav or footer |
| In-body internal links | 2-5 | Contextual, with descriptive anchor text |
| Related content module | 1 | "Related articles" or "Further reading" section |
| Breadcrumb path | 1 | Matches URL hierarchy |
| Hub/pillar link | 1 | If this is a cluster page, link back to pillar |

## Anchor Text Rules
1. **Descriptive, not generic** — "How to buy a domain with USDT" not "click here" or "read more"
2. **Include topic keywords naturally** — But don't force exact-match anchors on every link
3. **Varied anchor text** — Same target page can have different anchor text from different source pages
4. **Match anchor to target intent** — Anchor text should set correct expectation for what the user finds

## Internal Link Planning Process

### Step 1: Build the Site Graph
For each page, document:
- Which pages it links to (outlinks)
- Which pages link to it (inlinks)
- Anchor text for each link
- Link type (nav / breadcrumb / in-body / related-module)

### Step 2: Verify No Orphan Pages
Every page must have at least 2 inlinks from different source pages. Check:
- Is the page in navigation?
- Is the page linked from its parent/child pages?
- Is the page in the sitemap?

### Step 3: Verify Topic Coherence
Pages in the same topic cluster should be densely connected:
- Each cluster page links to the pillar and at least 1 sibling cluster
- Pillar page links to all its clusters
- FAQ pages link to corresponding guide/landing pages

### Step 4: Check Against Cannibalization
If two pages target the same primary keyword, they should NOT cross-link with anchor text that reinforces cannibalization. Instead:
- Merge the pages, OR
- Differentiate intent and link with intent-specific anchors

## Internal Link Quality Signals

| Signal | Good | Bad |
|--------|------|-----|
| Link position | In-body, contextual | Footer link farm |
| Anchor text | Descriptive, topic-relevant | "Click here", "Read more" |
| Link count per page | 2-8 relevant in-body links | 30+ random links |
| Link depth | Every page within 3 clicks of homepage | Pages 5+ clicks deep |
| Cross-cluster connections | Related clusters interlink | Completely isolated topic silos |

## Breadcrumb Implementation

Breadcrumbs must:
1. Match the URL hierarchy exactly
2. Be visible on the page (not just in schema)
3. Include BreadcrumbList schema
4. Start from Home, end at current page

Example for `/guides/how-to-buy-domain-with-usdt/`:
```
Home > Guides > How to Buy Domain with USDT
```

Schema:
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
    { "@type": "ListItem", "position": 2, "name": "Guides", "item": "https://example.com/guides/" },
    { "@type": "ListItem", "position": 3, "name": "How to Buy Domain with USDT", "item": "https://example.com/guides/how-to-buy-domain-with-usdt/" }
  ]
}
```
