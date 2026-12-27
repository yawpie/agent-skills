# Performance fixes

Start with measured baseline; preserve correct access, visual quality and interactions. Use framework-native features; avoid adding dependencies or changing rendering strategy without evidence.

- LCP: identify actual element and timing (server, resource discovery/download, rendering). Optimize relevant image/font/API or blocking resources; avoid lazy-loading LCP image, use appropriate responsive dimensions/priority.
- INP: inspect real interactions and long main-thread tasks; reduce unnecessary client JS/hydration, split non-critical work and costly handlers. Lab TBT is a diagnosis proxy, not field INP.
- CLS: reserve media/ad/embed space, manage font loading, avoid late layout shifts; test representative mobile/desktop layouts.
- Images: right-size and compress, use WebP/AVIF where compatible, maintain fallback/quality/alt, lazy-load below-fold assets appropriately; verify exact rendered image and accessibility.
- JS/CSS: inspect production build and network, remove unused/redundant dependencies, split/lazy-load noncritical routes, defer noncritical scripts, avoid duplicate bundles. Re-test interactions.
- HTTP/cache: use existing compression/cache infrastructure; check encoding, validators, static asset versioning, public revalidation and origin/CDN behavior; never cache private/auth/personalized responses across users/tenants. Preserve invalidation and noindex.
- Mobile: check responsive layout, essential content parity, touch and accessibility; avoid removing useful content to improve scores.

Compare production-like build before/after under matching conditions (device/network/cache, sample count, tool version). Record transferred assets, timings and relevant metrics; field CWV from authorized data only, otherwise Not tested. CDN or production checks remain post-deploy if inaccessible. No blanket performance or AI visibility guarantees.
