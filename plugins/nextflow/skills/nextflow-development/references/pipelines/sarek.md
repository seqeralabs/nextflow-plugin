<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# nf-core/sarek

**Version:** 3.7.1 — docs https://nf-co.re/sarek/3.7.1/, GitHub https://github.com/nf-core/sarek.
When updating, check the [releases page](https://github.com/nf-core/sarek/releases)
for breaking changes and update the version in the commands below.

## Test command

```bash
nextflow run nf-core/sarek -r 3.7.1 -profile test,docker
```

Expected: ~20 min, creates aligned BAMs and variant calls.

## Samplesheet format

```csv
patient,sample,lane,fastq_1,fastq_2,status
patient1,tumor,L001,USER_TUMOR_L001_R1_FQ_GZ,USER_TUMOR_L001_R2_FQ_GZ,1
patient1,tumor,L002,USER_TUMOR_L002_R1_FQ_GZ,USER_TUMOR_L002_R2_FQ_GZ,1
patient1,normal,L001,USER_NORMAL_R1_FQ_GZ,USER_NORMAL_R2_FQ_GZ,0
```

From BAM/CRAM, replace `lane,fastq_1,fastq_2` with `bam,bai` (or `cram,crai`):

```csv
patient,sample,bam,bai
patient1,tumor,USER_TUMOR_BAM,USER_TUMOR_BAM_BAI
patient1,normal,USER_NORMAL_BAM,USER_NORMAL_BAM_BAI
```

`status`: 0 = normal, 1 = tumor. Full specs in [samplesheets](../samplesheets.md#column-specs).

## Variant calling modes

Supply the user's samplesheet with `--input` and output destination with `--outdir`.

```bash
# Germline (single sample)
nextflow run nf-core/sarek -r 3.7.1 -profile docker \
    --genome GRCh38 \
    --tools haplotypecaller,snpeff

# Somatic (tumor-normal pair)
nextflow run nf-core/sarek -r 3.7.1 -profile docker \
    --genome GRCh38 \
    --tools mutect2,strelka,snpeff

# WES (exome)
nextflow run nf-core/sarek -r 3.7.1 -profile docker \
    --genome GRCh38 \
    --wes \
    --tools haplotypecaller,snpeff

# Joint germline (cohort): add
--tools haplotypecaller --joint_germline
```

## Parameters

`--tools` values:

- **Germline:** `haplotypecaller` (GATK), `freebayes`, `deepvariant` (GPU optional), `strelka`
- **Somatic:** `mutect2` (GATK), `strelka`, `manta` (structural variants)
- **CNV/SV:** `ascat` (copy number), `controlfreec` (CNV), `tiddit` (SV)
- **Annotation:** `snpeff`, `vep` (Variant Effect Predictor)

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--tools` | - | Comma-separated list of tools |
| `--genome` | - | `GRCh38`, `GRCh37` |
| `--wes` | false | Exome mode (requires `--intervals`) |
| `--intervals` | - | BED file for targeted regions |
| `--joint_germline` | false | Joint calling for cohorts |
| `--skip_bqsr` | false | Skip base quality recalibration |

## Output files

Locate analysis-ready alignments, germline or somatic variant calls,
annotations, and the MultiQC report in the run's actual output inventory.

Troubleshooting: see [troubleshooting](../troubleshooting.md#sarek). Full
[parameters](https://nf-co.re/sarek/3.7.1/parameters/),
[output](https://nf-co.re/sarek/3.7.1/docs/output/) and
[usage](https://nf-co.re/sarek/3.7.1/docs/usage/) docs.
