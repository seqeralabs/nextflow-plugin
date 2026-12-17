---
name: debug-seqera-failed-run
description: >
  Debug failed Nextflow Platform pipeline runs. Fetches workflow details, failed
  tasks, and logs to identify root causes and suggest fixes. Use when the user
  asks why a Platform run failed, to debug the last run, to diagnose a
  Seqera workflow error, or to triage recurring failures across runs and
  propose a fix for review.
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. For Seqera
operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md)
reference: `platform_*` examples describe API operations; discover exact names
and schemas with `search_seqera_api`, then invoke `call_seqera_api`. The host
manages OAuth.

# Debug Seqera Failed Run

Systematic analysis of failed Nextflow Platform runs: why the last run failed,
failed tasks, resource/storage/credential/config/input-data issues, and
actionable fixes.

## Core Approach

1. Resolve the workflow and workspace.
2. Fetch workflow details/progress before task logs.
3. Inspect failed tasks and their logs.
4. Use workflow-level logs for launch-time, staging, credential, or cascade failures.
5. Fingerprint the failing process and first real error line, especially when
   many tasks failed.
6. If the run/session has multiple attempts, compare them before recommending a fix.
7. Identify the root cause, not the first visible symptom; classify it and give
   an actionable fix.

## Progressive References

- [debug-workflow.md](references/debug-workflow.md): exact Platform calls and
  investigation checklist.
- [failure-patterns.md](references/failure-patterns.md): noisy logs, several
  failed tasks, or telling infrastructure from pipeline, config or input-data errors.
- [resume-and-attempt-history.md](references/resume-and-attempt-history.md):
  the run was resumed/retried or several attempts share a session/run.
- [fingerprints-and-cascades.md](references/fingerprints-and-cascades.md): many
  failed tasks, errors sharing a path/artifact, or downstream cascade symptoms.
- [recurring-failures-and-fix-handoff.md](references/recurring-failures-and-fix-handoff.md):
  several failed runs, recurring failures, a customized nf-core fork, or a fix
  proposed as a branch, pull request, or ticket.
- [fix-confidence.md](references/fix-confidence.md): incomplete logs, ambiguous
  category, or separating proven fixes from hypotheses.

## Diagnosis Principles

- Prefer explicit log evidence over exit-code guesses.
- Triage by category: launch/config, storage/staging/auth, transient compute,
  resource exhaustion, container/registry, then bioinformatics/tool/input.
- For cascades, report the original missing artifact, permission issue, or
  launch/config validation failure, not the downstream tasks.
- Quote short evidence excerpts; don't dump verbose logs.
- State confidence when evidence is incomplete; ask for `.command.err`, task
  stderr/stdout, or workflow logs instead of inventing a fix.
- Treat successful resumed-attempt deltas as strong clues, but claim causality
  only when the changed field matches the failed log evidence.

## Response Format

1. **Run summary** — pipeline, run name, status, duration, tasks succeeded/failed
2. **Root cause** — the specific error, context, and failure classification
3. **Failed tasks** — process(es), exit codes, process tags
4. **Evidence** — brief log excerpts
5. **Attempt history** — if a later resumed attempt succeeded, what changed
6. **Fix** — concrete next steps: retry/resume, more memory/disk, IAM or
   data-link changes, sample sheet correction, pipeline/config changes

## External References

- [Nextflow Platform troubleshooting](https://docs.seqera.io/platform/latest/troubleshooting)
- [Nextflow process error strategies](https://www.nextflow.io/docs/latest/process.html#error-strategy)
