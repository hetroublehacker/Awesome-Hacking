## 2026-05-13 - GitHub Redirects and Markdown Image Optimization
**Learning:** GitHub 301 redirects add measurable latency (~100-150ms per redirect). Optimizing the hero image in Markdown by using HTML <img> tags with explicit dimensions and fetchpriority="high" improves Largest Contentful Paint (LCP) and prevents Cumulative Layout Shift (CLS).
**Action:** Always verify links for redirects using `curl -sLI` and replace Markdown image syntax with optimized HTML <img> tags for critical above-the-fold assets.
