<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# nf-core/atacseq

**Version:** 2.1.2 — docs https://nf-co.re/atacseq/2.1.2/, GitHub https://github.com/nf-core/atacseq.
When updating, check the [releases page](https://github.com/nf-core/atacseq/releases)
for breaking changes and update the version in the commands below.

## Test command

```bash
nextflow run nf-core/atacseq -r 2.1.2 -profile test,docker
```

Expected: ~15 min, creates peaks and BigWig tracks.

## Samplesheet format

```csv
sample,fastq_1,fastq_2,replicate
CONTROL,USER_CTRL_REP1_R1_FQ_GZ,USER_CTRL_REP1_R2_FQ_GZ,1
CONTROL,USER_CTRL_REP2_R1_FQ_GZ,USER_CTRL_REP2_R2_FQ_GZ,2
TREATMENT,USER_TREAT_REP1_R1_FQ_GZ,USER_TREAT_REP1_R2_FQ_GZ,1
TREATMENT,USER_TREAT_REP2_R1_FQ_GZ,USER_TREAT_REP2_R2_FQ_GZ,2
```

`sample` is the condition/group; paired-end is required; `replicate` is an
integer. Full specs in [samplesheets](../samplesheets.md#column-specs).

For differential accessibility, pass a design file with `--deseq2_design USER_DESIGN_FILE`:

```csv
sample,condition
CONTROL,control
TREATMENT,treatment
```

## Parameters

Supply the user's samplesheet with `--input` and output destination with `--outdir`.

```bash
nextflow run nf-core/atacseq -r 2.1.2 -profile docker \
    --genome GRCh38 --read_length 50
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `--genome` | - | `GRCh38`, `GRCh37`, `mm10` |
| `--read_length` | 50 | Read length for MACS2 optimization |
| `--narrow_peak` | true | Narrow peaks (false for broad) |
| `--mito_name` | chrM | Mitochondrial chromosome name |
| `--keep_mito` | false | Keep mitochondrial reads |
| `--min_reps_consensus` | 1 | Min replicates for consensus peaks |

## Output files

Locate alignments, peaks, consensus peaks, coverage tracks,
library-complexity/TSS-enrichment reports, differential results if requested,
and the MultiQC report in the run's actual output inventory. Key outputs:
`*.mLb.mkD.sorted.bam` (analysis-ready alignments), `*.narrowPeak` (MACS2 peaks,
BED), `consensus_peaks.bed` (across replicates), `*.bigWig` (browser tracks).

## Quality metrics

| Metric | Good | Acceptable | Poor |
|--------|------|------------|------|
| Mapped reads | >80% | 60-80% | <60% |
| Mitochondrial | <20% | 20-40% | >40% |
| Duplicates | <30% | 30-50% | >50% |
| FRiP | >30% | 15-30% | <15% |
| TSS enrichment | >6 | 4-6 | <4 |

Fragment sizes should show nucleosomal periodicity (~50bp nucleosome-free,
~200bp mono-nucleosome).

## Downstream analysis

```r
library(ChIPseeker)
library(GenomicRanges)
peaks <- import("consensus_peaks.bed")
peakAnno <- annotatePeak(peaks, TxDb = TxDb.Hsapiens.UCSC.hg38.knownGene)
```

For motifs, run HOMER on the consensus peaks with the matching genome, writing
to a user-chosen destination.

Troubleshooting: see [troubleshooting](../troubleshooting.md#atac-seq). Full
[parameters](https://nf-co.re/atacseq/2.1.2/parameters/),
[output](https://nf-co.re/atacseq/2.1.2/docs/output/) and
[usage](https://nf-co.re/atacseq/2.1.2/docs/usage/) docs.
