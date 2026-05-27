## 2026-05-27 - Initial Performance Audit
**Learning:** Found several GitHub repository redirects (301) in README.md. Each redirect adds unnecessary latency (approx 100-200ms) and an extra HTTP round-trip.
**Action:** Plan to resolve these redirects to their final destinations to improve link traversal speed and reduce server load.
