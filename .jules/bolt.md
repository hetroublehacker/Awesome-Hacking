## 2025-05-14 - README Hero Image and Redirect Optimization
**Learning:** Standard Markdown image syntax lacks control over layout shift (CLS) and priority (LCP). Using HTML `<img>` tags with `width`, `height`, and `fetchpriority="high"` significantly improves Core Web Vitals for static pages. Additionally, GitHub redirects (301/302) add measurable latency (~100-150ms) which can be eliminated by resolving links to their direct targets.
**Action:** Always replace critical hero images with HTML tags and resolve redirects in resource lists to optimize for speed and stability.
