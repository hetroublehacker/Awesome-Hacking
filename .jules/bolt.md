## 2025-05-12 - Fixed GitHub 301 redirects
**Learning:** GitHub 301 redirects add measurable latency (~600ms+); resolving them to direct links is a primary performance optimization in this repo.
**Action:** Always check GitHub URLs for redirects using 'curl -sI' and update to the final destination.
