<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Fix Confidence and Evidence

Use when logs are incomplete, the failure is ambiguous/tool-level, or the user
asks which fix will likely work.

| Confidence | Evidence | How to answer |
| --- | --- | --- |
| High | Explicit decisive line: `OutOfMemoryError`, `NoSuchKey`, `AccessDenied`, `Errno 28`, malformed sample sheet, script compilation error | State the root cause and concrete fix ("Confidence: high — the log explicitly says ...") |
| Medium | Repeated fingerprint, process-level tool error, or partial traceback | Give the likely diagnosis, flag uncertainty, name the log that would confirm it |
| Low | Only Nextflow wrapper text, generic `exit status 1`, truncated logs, no stderr | Don't invent a fix or change memory/IAM/config yet; ask for `.command.err`, task stderr/stdout, workflow log |

For every diagnosis, separate: **Evidence** (short decisive lines),
**Inference** (category/root cause), **Confidence**, **Fix** (with resume
guidance), and **Missing evidence** if confidence is not high.

Avoid overclaiming:

- Generic `exit status 1` does not show infra, OOM, permissions, or a pipeline bug.
- A container that starts and emits domain-specific stderr is usually a
  tool/input failure unless there is explicit platform/resource evidence.
- Warnings before a later exception are noise; quote the exception.
