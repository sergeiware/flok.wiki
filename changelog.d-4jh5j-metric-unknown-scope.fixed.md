- An unknown metric now vetoes an act-mode recycle only when an asserted trigger reads it, so an unknown `cpu_baseline` blocks `wasted_cpu` and `age` but no longer blocks a recycle proposed by `rss`, `swap` or `responsiveness`. `health.log` still records every unknown metric.

---

Source: [`changelog.d/4jh5j-metric-unknown-scope.fixed.md`](https://github.com/sergeiwallace/ai-cli-utils/blob/main/changelog.d/4jh5j-metric-unknown-scope.fixed.md). Generated from the repository; edits made here are overwritten.
