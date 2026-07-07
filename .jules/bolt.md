# Bolt's Performance Journal

## 2025-05-14 - Hero Image Optimization
**Learning:** In static Markdown repositories, the hero image is often the largest bottleneck for Largest Contentful Paint (LCP) and Cumulative Layout Shift (CLS). Standard Markdown `![]()` syntax lacks layout hints, causing layout jumps.
**Action:** Always replace critical above-the-fold images with HTML `<img>` tags containing explicit `width`, `height`, and `fetchpriority="high"`.

## 2026-07-07 - Canonical Link Redirect Resolution
**Learning:** Resolving canonical 301 redirects in a static list reduces network latency by ~20-50ms per link by eliminating unnecessary roundtrips. Shields.io legacy badge formats are a frequent source of these redirects.
**Action:** Audit and update redirects to their canonical destinations during performance passes.
