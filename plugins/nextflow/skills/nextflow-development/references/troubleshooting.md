<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Troubleshooting

Quick fixes for common nf-core pipeline issues. Check `.nextflow.log` first.

## Exit Codes

Resource-related exit codes ([nf-core docs](https://nf-co.re/docs/usage/troubleshooting/crash_halfway)):

| Code | Cause | Fix |
|------|-------|-----|
| 137, 143 | Out of memory | `--max_memory '32.GB'` (`'64.GB'` for WGS) |
| 104, 134, 139, 247 | Out of memory | Increase `--max_memory` |
| 1 | General error | Check `.nextflow.log` |

Most pipelines auto-retry with 2x then 3x resources before failing. Cap
resources with `--max_cpus 8 --max_memory '32.GB' --max_time '24.h'`; check
availability with `nproc`, `free -h`, `df -h`.

## HPC/Singularity

Without Docker, use `-profile singularity`. If the cache needs configuring, set
`NXF_SINGULARITY_CACHEDIR` to a writable location for the execution environment.
For Docker, Nextflow and Java setup, see [environment-check](environment-check.md).

## Pipeline Failures

- **Container pull failed:** check network; try `-profile singularity`; offline,
  use `nf-core download <pipeline> -r <version>`.
- **"No such file":** samplesheet paths must be accessible to the execution
  environment; verify with `ls USER_FILE`.
- **Resume not working:** check the original task cache and work files still
  exist; review logs and config before choosing resume vs a new run. Remove
  cached data only with the user's authorization.

## RNA-seq

- **STAR index fails:** `--max_memory '64.GB'`, or supply a prebuilt `--star_index`.
- **Low alignment rate:** check the genome matches the species and FastQC for
  adapter contamination; try `--aligner hisat2`.
- **Strandedness detection fails:** set it explicitly, e.g. `--strandedness reverse`
  (`forward`, `reverse`, `unstranded`).

## Sarek

- **BQSR fails:** check known sites for the genome; `--skip_bqsr` for non-standard references.
- **Mutect2 no variants:** verify tumor/normal pairing (`status`: 0=normal, 1=tumor).
- **WGS out of memory:** `--max_memory '128.GB' --max_cpus 16`.
- **DeepVariant GPU:** configure the NVIDIA Docker runtime, or use CPU mode (slower).

## ATAC-seq

- **Low FRiP:** check the library-complexity report; may indicate over-transposition.
- **Few peaks:** `--macs_qvalue 0.1`, or broad peaks with `--narrow_peak false`.
- **High duplicates:** normal for low-input samples; removed by default; consider deeper sequencing.

## Getting Help

nf-core Slack: https://nf-co.re/join; issues: https://github.com/nf-core/<pipeline>/issues
