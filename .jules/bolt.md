## 2026-06-02 - [Optimizing Hero Images in Markdown]
**Learning:** In repositories with static Markdown content, replacing standard Markdown image syntax with HTML <img> tags for the hero image (the one above the fold) allows for using fetchpriority="high", which significantly improves Largest Contentful Paint (LCP). Additionally, explicitly setting width and height attributes prevents Cumulative Layout Shift (CLS).
**Action:** Always identify the Largest Contentful Paint (LCP) element in Markdown files and use HTML <img> tags with fetchpriority="high" and explicit dimensions for hero images.
