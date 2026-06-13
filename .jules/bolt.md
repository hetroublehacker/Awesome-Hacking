# Bolt's Performance Journal - Awesome Hacking

This journal tracks critical performance learnings for the Awesome Hacking repository.

## 2026-06-13 - Cleaning up verification artifacts
**Learning:** Playwright and other testing tools may generate temporary directories (e.g., `test-results/`) or hidden state files (e.g., `.last-run.json`) that can clutter a PR if not explicitly removed.
**Action:** Always verify the working directory for new untracked files or directories after running verification scripts and before submitting code for review.
