# Bolt's Performance Journal

## 2026-05-31 - Optimize Hero Image for LCP/CLS in Markdown
**Learning:** In static Markdown repositories, the hero image is often the Largest Contentful Paint (LCP) element. Standard Markdown syntax doesn't support width/height attributes, leading to Cumulative Layout Shift (CLS) as the browser can't reserve space.
**Action:** Replace hero images in READMEs with HTML <img> tags using explicit `width`, `height`, and `fetchpriority="high"` to optimize Core Web Vitals.
