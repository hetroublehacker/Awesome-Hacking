# Bolt's Performance Journal

## 2025-05-14 - Hero Image Optimization
**Learning:** In static Markdown repositories, the hero image is often the largest bottleneck for Largest Contentful Paint (LCP) and Cumulative Layout Shift (CLS). Standard Markdown `![]()` syntax lacks layout hints, causing layout jumps.
**Action:** Always replace critical above-the-fold images with HTML `<img>` tags containing explicit `width`, `height`, and `fetchpriority="high"`.
