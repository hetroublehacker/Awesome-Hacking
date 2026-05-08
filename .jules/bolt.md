## 2026-05-08 - [Optimized README.md Redirects]
**Learning:** In a static Markdown-based repository, performance bottlenecks often manifest as unnecessary HTTP redirects for external links and badges. Updating these to direct URLs measurably reduces latency for end-users.
**Action:** Use `curl -sI` to periodically scan for 3xx status codes in Markdown files and update them to their final destination.
