## 2025-05-23 - Page Load Optimization in Static Markdown
**Learning:** GitHub READMEs can be optimized for performance by resolving 301 redirects and using HTML `<img>` tags for hero images. Resolving redirects reduces latency by ~100-150ms per link by eliminating HTTP round-trips, and HTML attributes (`width`, `height`, `fetchpriority`) measurably improve LCP and CLS.
**Action:** Always check for repository redirects and use HTML for critical images in Markdown-based repositories to minimize layout shift and maximize loading speed.
