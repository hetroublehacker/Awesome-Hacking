# Bolt's Performance Journal

## 2025-05-14 - Hero Image Optimization
**Learning:** In static Markdown repositories, the hero image is often the largest bottleneck for Largest Contentful Paint (LCP) and Cumulative Layout Shift (CLS). Standard Markdown `![]()` syntax lacks layout hints, causing layout jumps.
**Action:** Always replace critical above-the-fold images with HTML `<img>` tags containing explicit `width`, `height`, and `fetchpriority="high"`.

## 2025-05-15 - GitHub Redirect Latency & Authority
**Learning:** Resolving GitHub 301 redirects from repository transfers (username/repo -> org/repo) eliminates measurable latency (~100-150ms per hop). However, these changes can be misperceived as pointing to non-authoritative forks.
**Action:** When updating redirecting links, always verify the target is the official new home (often an organization move) and not a personal fork to maintain trust while gaining performance.
