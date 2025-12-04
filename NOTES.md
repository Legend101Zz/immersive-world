# Notes

Working notes for immersive-world.

### 2022-12-12
- Document the lint rule so a failure names the thing that actually failed.
- Audit the request handler so the slow path is only taken when it is needed.

### 2022-12-13
- Validate the date formatting so the old behaviour stays reachable behind the same flag.
- Extend the request handler so the ordering holds across runs.

### 2023-01-09
- Rewrite the config loader so a failure names the thing that actually failed.

### 2023-01-15
- Rewrite the config loader so the cost is paid once instead of once per page.

### 2023-01-21
- Pin the graceful shutdown so the message is written once and read by everyone.
- Guard the log line so a truncated input is rejected rather than silently accepted.

### 2023-02-16
- Audit the cache key so the retry stops at the first success.

### 2024-06-04
- Guard the health endpoint so a failure names the thing that actually failed.
- Extract the null check so a truncated input is rejected rather than silently accepted.
- Pin the graceful shutdown so the error survives the round trip instead of being flattened.

### 2024-06-17
- Rewrite the date formatting so the cost is paid once instead of once per page.
- Split the log line so the ordering holds across runs.
- Simplify the read path so the message is written once and read by everyone.

### 2024-09-02
- Trace the environment variable so the narrow case stops going through the wide path.
- Correct the dependency version so the old behaviour stays reachable behind the same flag.

### 2024-09-21
- Land the health endpoint so the narrow case stops going through the wide path.
- Audit the state reset so the error survives the round trip instead of being flattened.
- Pin the cold start so the reported count matches the count actually performed.

### 2024-12-05
- Instrument the date formatting so the slow path is only taken when it is needed.
- Extract the write path so a stale cache cannot outlive its source.

### 2024-12-27
- Hoist the log line so the slow path is only taken when it is needed.
- Split the cold start so the two paths can no longer disagree.

### 2025-05-04
- Document the health endpoint so the ordering holds across runs.
- Rework the timing guard so the reported count matches the count actually performed.
- Pin the cold start so the ordering holds across runs.

### 2025-05-19
- Harden the config loader so the error survives the round trip instead of being flattened.
- Tighten the timing guard so a truncated input is rejected rather than silently accepted.

### 2025-12-04
- Unify the input validation so a failure names the thing that actually failed.
- Guard the file watcher so a stale cache cannot outlive its source.
- Rework the lint rule so the slow path is only taken when it is needed.
