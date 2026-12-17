---
name: nextflow-development
description: Run nf-core bioinformatics pipelines (rnaseq, sarek, atacseq) on sequencing data. Use when analyzing RNA-seq, WGS/WES, or ATAC-seq data—either local FASTQs or public datasets from GEO/SRA. Triggers on nf-core, Nextflow, FASTQ analysis, variant calling, gene expression, differential expression, GEO reanalysis, GSE/GSM/SRR accessions, or samplesheet creation.
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session and user-selected
locations for files and results. Each step links the procedure to follow with
ordinary shell tools (`curl`, `find`, `awk`, `nextflow`). For Seqera
operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md)
reference: `platform_*` examples describe API operations; discover exact names
and schemas with `search_seqera_api`, then invoke `call_seqera_api`. The host
manages OAuth.

# nf-core Pipeline Deployment

Run nf-core pipelines on local or public sequencing data, for researchers
without specialized bioinformatics training.

## Workflow Checklist

```
- [ ] Step 0: Acquire data (if from GEO/SRA)
- [ ] Step 1: Environment check (MUST pass)
- [ ] Step 2: Select pipeline (confirm with user)
- [ ] Step 3: Run test profile (MUST pass)
- [ ] Step 4: Create samplesheet
- [ ] Step 5: Configure & run (confirm genome with user)
- [ ] Step 6: Verify outputs
```

## Step 0: Acquire Data (GEO/SRA Only)

Skip if the user has local FASTQ files. Otherwise follow
[geo-sra-acquisition](references/geo-sra-acquisition.md): look up the series
with NCBI E-utilities (organism, BioProject), list runs and FASTQ URLs with the
ENA file report, group them by library strategy and layout, download the
confirmed group to the user's directory, and build the samplesheet.

**DECISION POINT:** after fetching study info, confirm which sample subset to
download (if several data types) and the suggested genome and pipeline.

## Step 1: Environment Check

**Run first; pipelines fail without it.** Follow the
[environment check](references/environment-check.md): Docker, Nextflow (23.04+)
and Java (17+) are critical and come with fix instructions; CPU, memory, disk
and network only warn. Read `install-nextflow` for current runtime
prerequisites. **Do not proceed until all critical checks pass.** For
HPC/Singularity, see [troubleshooting](references/troubleshooting.md).

## Step 2: Select Pipeline

**DECISION POINT: confirm with the user.**

| Data Type | Pipeline | Version | Goal | Details |
|-----------|----------|---------|------|---------|
| RNA-seq | `rnaseq` | 3.22.2 | Gene expression | [rnaseq](references/pipelines/rnaseq.md) |
| WGS/WES | `sarek` | 3.7.1 | Variant calling | [sarek](references/pipelines/sarek.md) |
| ATAC-seq | `atacseq` | 2.1.2 | Chromatin accessibility | [atacseq](references/pipelines/atacseq.md) |

To suggest one from the data, follow [data-type detection](references/data-type-detection.md)
(count FASTQ/BAM/CRAM files, score file and directory names).

## Step 3: Run Test Profile

**Validates the environment with small data; MUST pass before real data.**
Choose a writable `--outdir`.

```bash
nextflow run nf-core/<pipeline> -r <version> -profile test,docker --outdir <test-outdir>
```

Check the run's completion status and find its MultiQC report in the actual
output inventory. If it fails, see [troubleshooting](references/troubleshooting.md).

## Step 4: Create Samplesheet

Follow [samplesheets](references/samplesheets.md) for each pipeline's columns and to:

- discover FASTQ/BAM/CRAM files and pair R1/R2 by file-name markers;
- infer sample, lane, patient, tumor/normal status and replicate (for sarek,
  ask the user for tumor/normal status when the name doesn't show it);
- write absolute paths and [validate](references/samplesheets.md#validate)
  before writing.

For a user-provided samplesheet, check it against the same validation rules and
report errors by row before running.

## Step 5: Configure & Run

### 5a. Check genome availability

Follow [reference genomes](references/reference-genomes.md): map the organism
to a build, check whether it is an iGenomes key or already local, and download
FASTA/GTF only on request. Common keys: GRCh38 (human), GRCh37 (legacy), GRCm38
(mouse), R64-1-1 (yeast), BDGP6 (fly).

### 5b. Decision points

**DECISION POINT: confirm with the user:**

1. **Genome** to use.
2. **Pipeline options:** rnaseq `aligner` (star_salmon recommended, hisat2 for
   low memory); sarek `tools` (haplotypecaller germline, mutect2 somatic);
   atacseq `read_length` (50, 75, 100, or 150).

### 5c. Run pipeline

Pass the user's samplesheet with `--input` and output destination with
`--outdir`; take other values from the pipeline schema.

```bash
nextflow run nf-core/<pipeline> \
    -r <version> \
    -profile docker \
    --input <samplesheet> --outdir <outdir> \
    --genome <genome> \
    -resume
```

`-r` pins the version; `-profile docker` (or `singularity` on HPC); `--genome`
is an iGenomes key; `-resume` continues from the last checkpoint (also use it to
resume a failed run). If needed, cap resources:
`--max_cpus 8 --max_memory '32.GB' --max_time '24.h'`.

## Step 6: Verify Outputs

Check completion and find the MultiQC report in the run's actual output
inventory. Key outputs: rnaseq gene-count and TPM matrices; sarek VCF variant
calls and analysis-ready BAMs; atacseq peak calls and coverage tracks. For exit
codes and fixes, see [troubleshooting](references/troubleshooting.md).

## References

Besides the references linked above: [installation](references/installation.md)
(environment setup) and `references/config/pipelines/*.yaml` (per-pipeline
samplesheet columns, decision points, outputs and resources).

## Disclaimer

The bundled references and configurations cover only nf-core rnaseq, sarek, and
atacseq; for another pipeline, use its own documentation and schema.

It is intended for educational and research purposes and should not be considered production-ready without appropriate validation for your specific use case. Users are responsible for ensuring their computing environment meets pipeline requirements and for verifying analysis results.

Anthropic does not guarantee the accuracy of bioinformatics outputs, and users should follow standard practices for validating computational analyses. This integration is not officially endorsed by or affiliated with the nf-core community.

## Attribution

When publishing results, cite the appropriate pipeline. Citations are available in each nf-core repository's CITATIONS.md file (e.g., https://github.com/nf-core/rnaseq/blob/3.22.2/CITATIONS.md).

## Licenses

- **nf-core pipelines:** MIT License (https://nf-co.re/about)
- **Nextflow:** Apache License, Version 2.0 (https://www.nextflow.io/about-us.html)
- **NCBI SRA Toolkit:** Public Domain (https://github.com/ncbi/sra-tools/blob/master/LICENSE)
