# Inspection matrix

Use applicable checks only. Record direct evidence, affected templates and missing access; do not count a blocked or untested check as a failure without evidence of unintended behavior.

| Area | Inspect | Evidence/interpretation |
| --- | --- | --- |
| HTTP/discovery | HTTPS, final status, redirects/loops, soft 404, canonical host, robots.txt, sitemap index and representative entries | Fetch response and headers; sitemap URLs should resolve to intended canonical indexable pages; check accurate lastmod when present. |
| Indexing | robots rules by actual origin and product, meta robots, X-Robots-Tag, noindex, canonical, duplicate URLs, pagination, hreflang/reciprocity where relevant | Compare conflicting directives and canonical targets. A robots block can prevent discovery of noindex; canonical is a hint, not proof of indexing. Verify index coverage using authorized owner tools. |
| Delivery | Raw HTML vs rendered DOM; main text, titles, links, structured data; JavaScript errors, hydration, API dependency, lazy/interaction-only content; CDN/WAF responses | Use real HTML and browser DOM evidence; note crawler-specific capabilities rather than assuming every bot renders JS. A 403/429 or challenge may be a delivery issue or intended policy. |
| Site architecture | Internal crawlable links, descriptive anchors, orphan candidates, navigation, stable URL paths, redirects, mobile usability and accessible landmarks | Sitemap alone does not prove a page is linked or indexed. Consider performance bottlenecks with measured evidence. |
| AEO | Map natural user questions to pages; direct descriptive answers, headings, meaningful tables/lists/definitions, visible text alternatives, unambiguous units/context | Check factual answer completeness and readability for humans, not arbitrary paragraph length or keyword stuffing. |
| GEO | Unique first-party facts, useful original examples/data, citations to reliable sources, authorship/provenance, updated dates where appropriate, clear distinctions between claims and evidence | Verify claims against documented sources; never invent statistics, reviews, dates, credentials or guarantees. |
| Entities | Consistent organization/person/product/place names, official URLs, contacts, attribution, About/contact pages and relevant verified profiles | Identify ambiguity and contradictions; do not create fake profiles or misleading sameAs links. |
| Structured data | Supported schema types appropriate for page purpose (e.g. Organization, Article, Product, BreadcrumbList, LocalBusiness), JSON-LD syntax, identifiers, matching visible facts, no conflicting duplicates | Validate syntax and provider-specific support separately. FAQ markup is not a generic AI visibility requirement; eligibility varies. |
| Access policy | Search crawlers vs training crawlers vs user-initiated fetchers, robots rules and WAF/CDN/log evidence | Check current official documentation; maintain privacy/auth and owner's training choices. User-agent simulation alone cannot verify actual crawler identity or access. |
| Measurement | Index status, query impressions, citations/mentions, factual accuracy, referral sessions, relevant crawler activity | See measurement.md; separate direct observations from proxies. |

## Provider evidence

Consult current official documentation for the selected surfaces rather than hard-coding changing crawler names or requirements. Starting points:

- Google Search generative AI guidance: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google technical SEO and structured data: https://developers.google.com/search/docs
- OpenAI crawler roles and controls: https://developers.openai.com/api/docs/bots (search and model-training controls are separate).
- Microsoft/Bing AI reporting: https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/
- Perplexity crawler guidance: https://docs.perplexity.ai/guides/bots (verify current endpoint/provider).
- Schema vocabulary: https://schema.org/

Check robots directives against provider documentation, not blogs claiming universal bot requirements. If llms.txt is proposed, assess as optional experiment with a maintenance cost, not proof of indexability, AI training, citation or ranking. Do not generate unsupported special metadata or machine-only duplicate content.
