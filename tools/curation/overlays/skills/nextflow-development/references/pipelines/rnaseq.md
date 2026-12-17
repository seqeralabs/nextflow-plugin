<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# nf-core/rnaseq

**Version:** 3.22.2 — docs https://nf-co.re/rnaseq/3.22.2/, GitHub https://github.com/nf-core/rnaseq.
When updating, check the [releases page](https://github.com/nf-core/rnaseq/releases)
for breaking changes and update the version in the commands below.

## Test command

```bash
nextflow run nf-core/rnaseq -r 3.22.2 -profile test,docker
```

Expected: ~15 min, produces a MultiQC report.

## Samplesheet format

```csv
sample,fastq_1,fastq_2,strandedness
CONTROL_REP1,USER_CTRL1_R1_FQ_GZ,USER_CTRL1_R2_FQ_GZ,auto
CONTROL_REP2,USER_CTRL2_R1_FQ_GZ,USER_CTRL2_R2_FQ_GZ,auto
TREATMENT_REP1,USER_TREAT1_R1_FQ_GZ,USER_TREAT1_R2_FQ_GZ,auto
```

`sample` is alphanumeric with underscores; `fastq_2` is empty for single-end
(full specs in [samplesheets](../samplesheets.md#column-specs)). Strandedness:
`auto` infers from data (recommended); `forward` for TruSeq Stranded/dUTP
protocols; `reverse` for ligation-based; `unstranded` for non-stranded.

## Parameters

Supply the user's samplesheet with `--input` and output destination with `--outdir`.

```bash
nextflow run nf-core/rnaseq -r 3.22.2 -profile docker \
    --genome GRCh38
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--aligner` | `star_salmon` | `star_salmon`, `star_rsem`, `hisat2` |
| `--genome` | - | `GRCh38`, `GRCh37`, `mm10`, `BDGP6` |
| `--pseudo_aligner` | - | `salmon` for pseudo-alignment only |
| `--skip_trimming` | false | Skip adapter trimming |
| `--skip_alignment` | false | Pseudo-alignment only |

Custom reference: `--fasta` and `--gtf`, plus a compatible prebuilt
`--star_index` if available (otherwise the pipeline builds one).

## Output files

Locate the count and TPM matrices, alignments, MultiQC and execution reports
in the run's actual output inventory. Key outputs:
`salmon.merged.gene_counts.tsv` (DESeq2/edgeR input) and
`salmon.merged.gene_tpm.tsv` (normalized expression).

## Downstream analysis

```r
library(DESeq2)
counts <- read.delim("salmon.merged.gene_counts.tsv", row.names=1)
coldata <- data.frame(
    condition = factor(c("control", "control", "treatment", "treatment"))
)
dds <- DESeqDataSetFromMatrix(
    countData = round(counts),
    colData = coldata,
    design = ~ condition
)
dds <- DESeq(dds)
res <- results(dds, contrast = c("condition", "treatment", "control"))
```

Troubleshooting: see [troubleshooting](../troubleshooting.md#rna-seq). Full
[parameters](https://nf-co.re/rnaseq/3.22.2/parameters/),
[output](https://nf-co.re/rnaseq/3.22.2/docs/output/) and
[usage](https://nf-co.re/rnaseq/3.22.2/docs/usage/) docs.
