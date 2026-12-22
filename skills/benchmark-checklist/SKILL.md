---
name: benchmark-checklist
description: Verify a measured speedup, slowdown, or performance comparison before reporting it. Use when benchmarking a change or reviewing benchmark evidence.
---

# Benchmark checklist

1. State the claim in user terms: which operation, workload, metric, and unit? Use the project's existing benchmark. Compare baseline and candidate under the same representative data, build settings, concurrency, and cache conditions.
2. Prove the work finished **inside the timer**. Await the result, count completed operations and errors, and check outputs against an expected value. A rejected request or a skipped write can look fast.
3. Alternate baseline and candidate for at least five measured runs each. Record the median and range for each side. If the gap is smaller than normal run-to-run variation, report **no measurable difference**. A requested one-run estimate is fine if labeled; it cannot establish a winner.
4. Check that the result explains what a user waits for. If you measured only a helper, limit the claim to that helper. Report **inconclusive** if the outputs, completed work, or conditions aren't comparable; name what's missing.

Lead with **faster**, **slower**, **no measurable difference**, or **inconclusive** for the stated workload. Show a compact baseline/candidate table with units, median, range, run count, and errors; include the command and input needed to repeat it. Use a labeled graph instead when several load levels reveal a trend the table hides.
