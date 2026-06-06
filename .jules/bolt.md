## 2025-05-14 - [Image Optimization in Markdown]
**Learning:** In static Markdown repositories, replacing standard image syntax with HTML `<img>` tags allows for explicit `width`, `height`, and `fetchpriority` attributes. This effectively prevents Cumulative Layout Shift (CLS) and can improve Largest Contentful Paint (LCP) by reserving space and prioritizing critical assets.
**Action:** Use HTML `<img>` tags for hero images or large assets in READMEs to enhance perceived performance and stability.
