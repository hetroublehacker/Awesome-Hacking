## 2025-05-11 - [README Performance Optimization]
**Learning:** GitHub repositories that have been renamed or transferred cause 301 redirects, adding ~170ms+ of latency per click. Additionally, standard Markdown images lack width/height attributes, causing Cumulative Layout Shift (CLS).
**Action:** Always resolve GitHub 301 redirects to direct URLs and use HTML `<img>` tags with `width`, `height`, and `fetchpriority="high"` for hero images in Markdown files.
