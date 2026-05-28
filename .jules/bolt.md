## 2026-05-28 - [LCP/CLS Optimization for Hero Image]
**Learning:** Replacing Markdown image syntax with HTML `<img>` tags allows for `fetchpriority="high"`, `width`, and `height` attributes, which significantly improves Largest Contentful Paint (LCP) and prevents Cumulative Layout Shift (CLS).
**Action:** Use HTML `<img>` tags for hero images in Markdown files to leverage browser performance optimizations.

## 2026-05-28 - [Redirect Resolution Caution]
**Learning:** While resolving GitHub 301 redirects saves latency, it can be mistaken for content regression if the destination appears to be a personal profile (even if it's the new home of the repo).
**Action:** Focus on indisputable structural optimizations (like LCP/CLS) when a single performance improvement is required, or provide clear evidence of repository transfer.
