## 2026-05-18 - Playwright Verification of Local Assets
**Learning:** Using `page.set_content()` with relative paths to local assets (like images) fails in Playwright because there is no base URL to resolve the paths.
**Action:** Use a local server (e.g., `python3 -m http.server`) and `page.goto()` to ensure local assets resolve correctly during frontend verification.

## 2026-05-18 - Latency of GitHub Redirects
**Learning:** GitHub 301/302 redirects for renamed or transferred repositories add measurable latency (often 100-200ms) to each request.
**Action:** Always resolve redirects to direct links as a primary performance optimization in curated lists.
