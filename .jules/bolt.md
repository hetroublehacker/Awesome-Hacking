## 2025-01-24 - [LCP/CLS Optimization for Hero Images]
**Learning:** Standard Markdown image syntax lacks support for width/height attributes, leading to Cumulative Layout Shift (CLS) as the browser calculates dimensions post-download. For "above the fold" hero images, this also delays the Largest Contentful Paint (LCP) because the browser doesn't prioritize the fetch.
**Action:** Replace Markdown hero images with HTML <img> tags using explicit 'width' and 'height' attributes to reserve space (preventing CLS) and 'fetchpriority="high"' to signal importance to the browser's preload scanner.
