<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Failure Fingerprints and Cascades

Use when many tasks failed, logs are noisy, or failures move between processes
after retry/resume.

## Build a fingerprint

```text
normalized_process + first_real_error_line + failure_category
```

- `normalized_process`: drop sample tags, retry suffixes like `(1)`, long IDs.
- `first_real_error_line`: first deterministic exception/tool/platform error,
  not the final Nextflow wrapper line; strip IDs and long object paths.
- `failure_category`: from [failure-patterns.md](failure-patterns.md).

## Find the root fingerprint

1. Group failed tasks by fingerprint; one shared fingerprint is one root cause.
2. Prefer the earliest deterministic platform/tool error over later wrapper failures.
3. Look for shared artifacts, paths, buckets, references, sample IDs, or outputs.
4. If downstream tasks miss files an earlier failed task should produce, the
   upstream producer is the root cause.
5. Report secondary failures as cascade symptoms. Fix/rerun the upstream
   producer, then resume so completed tasks are reused.

## Cascade patterns

| Pattern | Root cause | Do not blame |
| --- | --- | --- |
| Upstream process fails, downstream tasks report missing output | Upstream tool/resource/staging issue | Each downstream task |
| Many tasks show the same `AccessDenied` path | Shared IAM/data-link/bucket policy | Individual tools |
| Many tasks show the same `NoSuchKey` / `No such file` object | Shared path/sample sheet/object key | Scheduler or compute env |
| Workflow-level validation fails before tasks | Config/params/sample sheet | Any task process |
| First task OOMs, later tasks cannot find its output | OOM in first task | Downstream missing files |

If logs are truncated, ask for the first exception in `.command.err` for the
earliest failed process.
