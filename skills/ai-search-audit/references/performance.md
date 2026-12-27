# Delivery and performance checks

Sample representative templates and mobile viewport before proposing fixes. Use existing browser/devtools, Lighthouse or owner reports where available; measure, do not guess.

| Group | Inspect / evidence |
| --- | --- |
| Core Web Vitals | LCP, INP, CLS from authorized CrUX/Search Console/RUM if available; record URL vs origin, device, percentile and date/window. Lab LCP/CLS and TBT/interaction traces diagnose issues; TBT is not field INP. If only lab data, report field metrics Not tested. Verify current thresholds from official docs. |
| Mobile | Viewport, content parity, overflow, touch interactions, readable text, accessible images/links; representative pages at mobile width. |
| HTTP | Content-Encoding (gzip/Brotli where worthwhile), Cache-Control/ETag, repeat fetch, CDN cache behavior and response timing; distinguish static immutable from public HTML and user-specific data. Never recommend shared caching of private/personalized pages. |
| Bundles | Inspect production build output/network waterfall for transferred JS/CSS, blocking resources, duplicate/heavy dependencies and hydration cost. Prefer measured bottlenecks; no arbitrary bundle limits. |
| Images/fonts | Inspect dimensions, responsive srcset/sizes, modern formats (WebP/AVIF when appropriate), compression, lazy loading below fold, LCP resource priority, alt text and layout shifts; preserve quality/accessibility. |

Record device/network/cache conditions, tool versions and multiple comparable samples when practical. Compare against baseline, not a single score. Use https://web.dev/vitals/ and https://developer.chrome.com/docs/lighthouse/ for current measurement guidance. Performance and social metadata are not proof of AI visibility.
