# Core technical checks

Use one check per shared root cause; record URL/template, observed and expected behavior, evidence and gaps.

| Group | Inspect | Evidence / interpretation |
| --- | --- | --- |
| HTTP | HTTPS/host variants, status, permanent redirects where appropriate, chains/loops, mixed content, missing URL status and useful custom 404 | Compare final origin, headers and actual 404/410 vs soft 404 (error body with 200). |
| Index | robots.txt per origin, sitemap index/entries, meta robots, X-Robots-Tag, noindex, nosnippet, max-snippet, data-nosnippet and other supported controls | Compare public intent and owner policy; blocked fetch may prevent seeing noindex; snippet constraints may affect eligibility/extraction depending on engine. Do not remove intentional restrictions. |
| URLs | Stable readable paths, canonical/duplicate variants, pagination, locales/hreflang reciprocity where relevant | Check canonical and alternate targets, redirects and response status. Canonical is a hint, not proof of indexing. |
| Sitemap | Intended canonical indexable URLs, lastmod accuracy where present, stale/duplicate/error/private URLs | Verify sample responses and source generation; sitemap alone is not proof of discovery/indexing. |
| Discovery | Crawlable links, broken internal links, anchors, breadcrumbs, navigation, orphan candidates | Bounded crawl/sample; distinguish inaccessible links from broken ones; test relevant templates and external links where feasible. |
| Rendering | Raw HTML vs rendered DOM, meaningful content, links/metadata, CSR/API dependencies, lazy/interaction-only content, missing JS, login | Measure gap rather than assume every crawler renders JS; check mobile content parity and semantics. |
| Schema | Type appropriate to page (Organization, Article, Product, BreadcrumbList, LocalBusiness, etc.), valid JSON-LD, stable IDs, no conflicting nodes, facts match visible content | Parse and check provider-specific eligibility separately; FAQ markup not a generic AI requirement. |
| Crawler policy | Search vs training vs user-initiated clients; relevant Googlebot, OAI-SearchBot and other selected search agents; robots, CDN/WAF, real server logs | Confirm current provider roles/directives; distinguish verified identity from spoofed UA; 403/429/challenge may be intended. Keep privacy, auth, training choices. |
| Coverage | Owner index inspection, sitemap coverage/error reports and search metrics when authorized | Public site: query is a hint only; accessible != indexed != cited. |

## Provider starting points

Verify current official docs for selected engine, crawler roles and supported controls; avoid hard-coded universal bot rules.

- Google Search / AI features: https://developers.google.com/search/docs
- OpenAI search vs training: https://developers.openai.com/api/docs/bots
- Bing Webmaster Tools: https://www.bing.com/webmasters/
- Perplexity crawler guidance: https://docs.perplexity.ai/guides/bots (verify current URL).
- Schema vocabulary: https://schema.org/

Treat llms.txt and other emerging formats as optional experiments, not search/index/citation requirements. No hidden content, machine-only duplicate pages or blanket bot allowlists.
