## 2025-06-01 - Optimizing Hero Image for LCP/CLS in Markdown
**Learning:** In repositories consisting primarily of Markdown (like curated lists), the most impactful performance optimizations often involve replacing standard Markdown image syntax with HTML <img> tags to gain control over layout stability and loading priority.
**Action:** Use <img> tags with explicit width/height and fetchpriority="high" for hero images in READMEs to improve Core Web Vitals (CLS and LCP).
