<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Failed Pipeline Diagnosis Patterns

## Diagnosis rules

- **Separate root cause from symptoms.** If the workflow log shows launch-time
  validation, permission, or staging errors, don't blame a downstream task that
  failed because of the missing artifact/permission.
- **Prefer explicit log evidence over exit codes.** 137 often means OOM, but
  Platform may report `OutOfMemoryError` with another code (e.g. 247). Empty
  output plus `Host EC2 ... terminated` is host loss, not a tool error.
- **Ignore non-fatal warnings** when a later traceback or platform error gives a
  concrete cause (e.g. pandas warnings before `Errno 28`).

## Category-first triage

Stop at the first category with strong log evidence, and name it in the answer:

1. **Launch / workflow-level:** malformed params, sample sheet, config,
   credentials, plugin download, or script compilation before tasks start.
2. **Storage / staging / publish:** missing object, bad path, data link
   mismatch, IAM denial, local/cloud path mismatch.
3. **Transient compute / scheduler:** EC2 host termination, spot interruption,
   external scheduler kill, queue/walltime eviction.
4. **Resource exhaustion:** OOM, disk/scratch full, quota, timeout.
5. **Container / registry:** image missing or pull denied.
6. **Bioinformatics/input/tool:** tool rejected FASTQ/BAM/VCF/reference, sample
   metadata (invalid contig/sample names, reference/index mismatch), or options.
7. **Unknown:** best evidence-backed hypothesis, plus the log that would decide it.

## Common Platform failure patterns

| Pattern | Cause | Fix |
|---------|-------|-----|
| `OutOfMemoryError`, `Out of memory`, `Killed`, `Exit status 137`, `oom-kill` | OOM killed | Increase process `memory` (and Java `-Xmx`/heap consistently); resume |
| `No space left on device`, `Errno 28`, disk quota, `quota exceeded`, `not enough space` | Disk or scratch full | Increase task disk/scratch, point `TMPDIR` at a larger volume, or clean work dirs |
| `Host EC2 ... terminated`, missing exit status, empty output | Transient host/preemption | Resume/retry; if repeated, check AWS Batch/spot interruption and CE stability |
| `terminated for an unknown reason -- Likely it has been terminated by the external system`, `exit status 143`, `SIGTERM`, `preempt`, `evict`, `timeout` | Scheduler termination/preemption/time limit | Retry/resume; inspect scheduler events, spot interruptions, walltime limits |
| `AccessDenied`, `Access Denied`, `not authorized`, `403`, `Permission denied`, `Unable to locate credentials`, `ExpiredToken` | IAM / storage / registry permissions | Fix CE role, bucket policy, data link or temporary credentials, or registry login |
| `No such file or directory`, `FileNotFoundException`, `NoSuchKey`, `Cannot find any reads matching`, `Unable to access path`, `MissingFileException` (often with `s3:`, `gs://`, `az://` paths) | Missing input/path/staging | Verify sample sheet paths, data links, object keys, staging/publish config |
| `Malformed row`, `Invalid number of columns`, `samplesheet`, `schema validation`, `invalid accession`, incompatible reference, malformed FASTQ/FASTA/VCF/BAM | Bioinformatics input validation | Fix sample sheet/reference/input per pipeline docs |
| `No such variable`, `Script compilation error`, `Unknown process`, `Missing process`, `Channel not found`, `Unknown parameter`, `Cannot invoke method`, `No such property` | Nextflow script/config error | Fix pipeline/module code or param names/types before retrying |
| `pull access denied`, `manifest unknown`, `image not found`, `repository does not exist`, `unauthorized: authentication required` | Container pull/auth | Verify container name/tag and registry credentials |
| `Exit status 139`, `segmentation fault`, `core dumped` | Tool/container crash | Check inputs and container version; consider updating/pinning the image |
| `Exit status 1` + stderr | Tool/script error | Read the task log for the real error before classifying |

## Resume / retry guidance

- **Transient compute/preemption:** resume/retry first; work may be reusable.
- **OOM or disk/scratch:** increase `memory`, heap, `disk`, or scratch/TMPDIR,
  then resume. A plain resume will fail in the same place.
- **Missing input/path/staging:** fix the sample sheet, object key, data link,
  or path first; then resume.
- **Permissions/auth:** fix IAM, bucket policy, data link or temporary
  credentials, or registry auth first; then resume.
- **Script/config/params:** fix code/config/params first; resume reuses work
  but is not the fix.
- **Bioinformatics/tool/input:** fix the rejected input, metadata, or option first.

If a resumed run fails with a different category or fingerprint, the first issue
may have been unblocked; debug the new failure as the current root cause.

## Ambiguous failures

1. Take the **failing process** from `Error executing process > '...'`.
2. Find the **first real error line** in stderr, not the final Nextflow wrapper line.
3. Mention the **repository/pipeline family**; some errors are pipeline-specific.
4. Fingerprint and group multiple failures (see
   [fingerprints-and-cascades.md](fingerprints-and-cascades.md)).
5. If uncertain, say so and ask for the task stderr / `.command.err` /
   workflow log section needed.

Example language: "This appears to be a tool-level failure inside `<process>`,
not infra, because the container started and produced a domain-specific error."
"I see no evidence of OOM, disk, host termination, or permissions; next, inspect
the first exception in `.command.err`."
