<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Resume and Attempt History

Use when the user retried/resumed, or several attempts share a Nextflow session,
run name, launch lineage, or workflow family.

A resumed failed attempt does **not** prove resume fixed anything; often the
same issue failed again. If a later attempt succeeded, its deltas are clues, but
a changed field is the fix only if it matches the failure evidence.

## Attempt-chain workflow

1. Identify the current failed attempt from the Platform workflow details.
2. Find earlier/later attempts: prefer the same Nextflow session; otherwise same
   workspace + run name / launch lineage / repository + user + nearby timestamps.
   If a later attempt succeeded, compare against it before giving generic advice.
3. Compare: category, failing process, first real error line, exit status,
   [fingerprint](fingerprints-and-cascades.md), resources (`memory`, heap,
   `disk`, `cpus`), params/command line (per key), work/launch directory and
   input paths, revision/commit, profile, compute environment, Wave/Fusion,
   container image.
4. Explain whether the resume changed the failure or unblocked it.

## Interpretation

| Observation | Guidance |
| --- | --- |
| Same fingerprint after resume | The attempted fix missed the root cause; change resource/path/config/input before resuming again ("Resume alone is unlikely to fix it") |
| Same category, different process | Possible cascade or next task reached; find the earliest/root process |
| Different category after resume | First issue may be fixed or bypassed; debug the new one as the current root cause |
| OOM/disk repeats | Increase memory/heap/disk/scratch/TMPDIR, then resume |
| Transient host loss disappears | Resume worked; continue only if a new deterministic failure appears |
| Missing path/permission/config repeats | Resume can't fix it; fix path, data link, IAM, config, or params first |
| Success after params/command line changed | Name the changed fields and tie them to the failed log evidence |
| Success after resources changed | Give before/after values and whether they match the evidence |
| Success after revision/commit changed | Point to the change without claiming details absent from logs |
| Success, only incidental metadata changed | Report it; ask for config/params/logs if the fix is unclear |

With failed-only history, say the conclusion comes from comparing failed attempts
and the final fix is unproven.

## Failed-to-successful comparisons

When a successful resumed attempt exists, add an **Attempt history** section:

1. State that a later attempt in the same chain succeeded.
2. List concrete deltas: memory/CPU, params, command line, work directory,
   profile/compute settings, Wave/Fusion, container, revision/commit.
3. Rank likely fixes: failed-log symptom plus matching delta is strongest; a
   delta without matching evidence is suggestive; generic retry advice weakest.
   E.g. if resources changed but the log shows a missing input, treat the
   resource change as context, not the fix.
4. Focus by category:
   - **OOM/disk/resource:** memory/CPU/disk fields, `max_memory`/`max_cpus`,
     heap, scratch/TMPDIR, profile
   - **Missing input/path:** `input`, `samplesheet`/`sample_sheet`, `bam`,
     `bed`, `vcf`, `fastq`, bucket/path params, command line, work/launch
     directory, reference params if the missing file is a reference/index
   - **Storage/auth:** `outdir`, work/publish paths, bucket params, data links,
     credential settings, Fusion/Wave/profile
   - **Script/config:** config options/files, revision/commit, command line,
     params named in the error
   - **Transient compute:** success after retry may suffice; resource/compute
     changes are context
5. Ignore noisy deltas unless they match the error: run IDs, dates, trace
   suffixes, sample IDs, department, instrument metadata such as `machine`,
   unrelated output naming.
