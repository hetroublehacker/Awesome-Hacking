## 2026-05-30 - Hero Image Optimization in Markdown
**Learning:** Optimizing the hero image in a Markdown-based repository significantly improves Core Web Vitals (LCP and CLS). Using an HTML <img> tag instead of Markdown syntax allows for `width`, `height`, and `fetchpriority` attributes. In environments without PIL, the `file` command is a reliable way to verify image dimensions.
**Action:** Always prefer HTML <img> tags for hero images in READMEs to specify dimensions and priority. Use the `file` command to retrieve image metadata when Python libraries are missing.
