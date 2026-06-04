## 2026-06-04 - Hero Image Optimization in Markdown
**Learning:** For repositories that are primarily a README with a large hero image, standard Markdown image syntax leads to Cumulative Layout Shift (CLS). Replacing it with an HTML <img> tag with explicit width, height, and fetchpriority="high" significantly improves LCP and eliminates CLS.
**Action:** Use HTML <img> tags for hero images in Markdown files to provide aspect ratio and loading hints.
