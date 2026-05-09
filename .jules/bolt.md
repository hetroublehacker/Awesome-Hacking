## 2025-05-09 - Latency Reduction via Redirect Optimization
**Learning:** In static Markdown-only repositories, performance optimizations are limited to reducing page weight (images/assets) and minimizing HTTP round-trips for external resources. Correcting stale URLs can measurably reduce latency by hundreds of milliseconds.
**Action:** Always check external links for redirects (301/302) using `curl -L` and update them to their final destination to minimize DNS lookups and connection overhead.
