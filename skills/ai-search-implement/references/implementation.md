# Implementation patterns

Choose only patterns justified by findings; do not rewrite stack or introduce infrastructure solely for AI search.

## Rendering and discovery

- Static sites: emit full meaningful HTML at build time, stable navigation anchors and metadata from content; rebuild on relevant content updates.
- SSR/SSG frameworks (Next.js, Nuxt, Astro, SvelteKit, etc.): identify router/version and use server/build rendering for intended public content and native metadata/sitemap mechanisms. Preserve caching, revalidation, error handling and client interactivity; smoke-test production build, not only dev server.
- CSR SPAs: measure raw HTML gap first. Consider targeted prerendering, framework-supported SSR/SSG or server-rendered public routes only after assessing deployment constraints and maintenance. Do not serve divergent bot-only pages.
- CMS/dynamic/tenant sites: derive absolute canonical URLs, metadata, sitemap and structured data from published records and trusted tenant-domain configuration. Validate origins, enforce tenant isolation, exclude draft/private/deleted content, prevent cross-tenant URLs or cached content. Handle locale and pagination intentionally.
- API/edge/CDN: inspect routing, cache behavior, status/error mapping, WAF and headers. Avoid broad security exceptions or blanket bot allowlists; if legitimate crawler traffic is blocked, propose narrow verified configuration and obtain operator approval.

## Content and metadata

- Prefer clear headings, visible concise answers, contextual details, stable URLs and meaningful internal links. Use tables/lists where they improve readability. Improve existing pages instead of producing repetitive SEO doorway pages.
- Use unique descriptive titles and appropriate descriptions, consistent canonical targets, stable URLs, legitimate permanent redirects, accurate language alternates and index/snippet directives. Preserve intentional nosnippet/max-snippet/data-nosnippet where supported; do not remove them without verified owner intent. Fix broken internal targets and ensure missing records return real 404/410 with helpful error UI, not soft 404. Ensure sitemap contains intended canonical indexable URLs; generate accurate lastmod only from meaningful content updates.
- Preserve intended robots restrictions, noindex for nonpublic variants and actual authentication/authorization. robots.txt is not access control. A blocked crawler may not see noindex. Do not blindly remove exclusions; verify authorized public scope.
- Prefer appropriate schema.org types supported by the data. Use authoritative entity identifiers and facts, stable IDs and safe JSON serialization (prevent closing script-tag injection from dynamic data). Match the visible page, avoid duplicate nodes and invented sameAs values; validate with a parser and appropriate official tools where accessible.
- Do not equate schema validity with search feature eligibility or AI citation. Verify provider and framework docs at execution time.

## Regression checklist

For representative affected public and excluded routes, check GET status and headers, original HTML and rendered text/links, canonical origin, meta/X-Robots-Tag, applicable robots rules, sitemap coverage and JSON-LD. Test invalid/missing records, locale/tenant boundaries, draft/private routes, escaping and stale/cache behavior where relevant. Check new redirects, true 404 behavior, snippet policy and metadata uniqueness as applicable. Use existing integration-test framework and fixtures; avoid installing heavy tooling for a single check.

Record exact commands, route samples and expected/observed outcomes. Retest production after authorized deployment because CDN, environment and runtime settings can differ from local checks. Confirm search and training controls independently with current provider documentation. Monitor indexing, citations and referrals independently; never promise ranking changes.
