# Bolt's Performance Journal - Critical Learnings Only

## 2024-06-15 - Optimizing Hero Image for LCP/CLS
**Learning:** In static Markdown repositories, the hero image is often the Largest Contentful Paint (LCP) element. Using standard Markdown syntax `![]()` lacks attributes like `width`, `height`, and `fetchpriority`, leading to Layout Shift and slower prioritization.
**Action:** Replace critical Markdown images with HTML `<img>` tags, specifying `width`, `height`, and `fetchpriority="high"` to optimize for LCP and prevent CLS.
