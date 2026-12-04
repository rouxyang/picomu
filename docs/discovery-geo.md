# Picomu（ピコム）Public Discovery & GEO Technical Reference

Official endpoint reference for crawlers, RSS readers, and generative search indexing on `https://picomu.com/`.

## Crawl & Discovery Endpoints

| Endpoint | URL | Description |
| :--- | :--- | :--- |
| Robots Policy | [https://picomu.com/robots.txt](https://picomu.com/robots.txt) | RFC 9309 rules allowing major search and AI search crawlers |
| Sitemap Index | [https://picomu.com/sitemap-index.xml](https://picomu.com/sitemap-index.xml) | Aggregates 6 sitemap shards (`games`, `categories`, `tags`, `topics`, `articles`, `static`) |
| RSS 2.0 Feed | [https://picomu.com/rss.xml](https://picomu.com/rss.xml) | Latest published games and articles feed |
| LLM Summary | [https://picomu.com/llms.txt](https://picomu.com/llms.txt) | Concise Japanese discovery summary |
| LLM Catalog | [https://picomu.com/llms-full.txt](https://picomu.com/llms-full.txt) | Extended representative catalog of categories, games, topics, and articles |

## Structured Data & URL Structure

- **Primary Language**: Japanese (`ja`, canonical root URLs without language prefix).
- **Schema.org `@graph`**: `Organization`, `WebSite` (with `SearchAction` `/find?q={search_term_string}`), `WebPage` / `CollectionPage` / `ItemPage`, plus `VideoGame` / `WebApplication`, `Article`, `BreadcrumbList`, and `FAQPage` where applicable.
- **Canonical Routes**:
  - Games: `https://picomu.com/gemu/{slug}`
  - Articles: `https://picomu.com/post/{slug}`
  - Categories: `https://picomu.com/{slug}`
  - Topics: `https://picomu.com/topics/{slug}`
  - Tags: `https://picomu.com/tags/{slug}`
