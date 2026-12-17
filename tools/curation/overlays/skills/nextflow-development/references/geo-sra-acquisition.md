<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# GEO/SRA Data Acquisition

Download raw reads from NCBI GEO/SRA and prepare them for nf-core pipelines
(reanalysis, validation, comparison with public cohorts), e.g. "Find
differentially expressed genes in GSE309891 (drug-treated vs control)".

All lookups use public HTTPS APIs without credentials:

- NCBI E-utilities: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/` (under 3 requests/second without an API key)
- ENA Portal API: `https://www.ebi.ac.uk/ena/portal/api/`

**Requirements:** `curl`, `awk`, `md5sum` (or `md5` on macOS), network access
to NCBI and ENA; SRA Toolkit only for the SRA fallback.

Always fetch study info first, **ask before downloading** (present groups and
sizes), suggest genome and pipeline, then return to the SKILL.md workflow.
Example question: "Which sample group would you like to download?" with options
"RNA-Seq:PAIRED (42 samples, ~192 GB)", "RNA-Seq:SINGLE (7 samples, ~11 GB)",
"All samples (49 samples, ~203 GB)".

## Step 1: Fetch Study Information

1. Find the series UID in GEO DataSets. Results include samples and platforms;
   use the one whose `accession` equals the GSE (series UID is `200` plus the
   zero-padded number, e.g. GSE110004 → `200110004`).

   ```bash
   curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=gds&term=GSE110004%5BAccession%5D&retmode=json"
   ```

2. Fetch its summary:

   ```bash
   curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=gds&id=200110004&retmode=json"
   ```

   Fields in `result.<uid>`:

   | Field | Meaning |
   |-------|---------|
   | `title`, `summary` | Title and abstract ("This SuperSeries is composed of..." marks a SuperSeries) |
   | `taxon` | Organism, used to suggest the genome |
   | `n_samples` | Number of GSM samples |
   | `entrytype`, `gdstype` | Series type and assay description |
   | `bioproject` | Linked BioProject (e.g. `PRJNA432544`), used to find runs |
   | `gpl`, `pubmedids` | Platforms and publications |

3. If `bioproject` is empty, follow
   `elink.fcgi?dbfrom=gds&db=bioproject&id=<uid>&retmode=json`, then
   `esummary.fcgi?db=bioproject&id=<linked id>&retmode=json` and read `project_acc`.

**Report:** title, organism with suggested genome ([reference genomes](reference-genomes.md)),
sample and run counts, data types, download size (Step 2), suggested pipeline
([Supported Pipelines](#supported-pipelines)) and a ~300-character summary.
Offer to save this as JSON.

## Step 2: Review Sample Groups

List runs with the ENA file report for the BioProject (it also accepts an SRA
study `SRP…`, experiment, sample or run accession, but not a GSE):

```bash
curl -s "https://www.ebi.ac.uk/ena/portal/api/filereport?accession=PRJNA432544&result=read_run&format=tsv&fields=run_accession,sample_alias,sample_title,library_strategy,library_layout,scientific_name,read_count,base_count,fastq_ftp,fastq_bytes,fastq_md5,secondary_study_accession" > runs.tsv
```

| Field | Meaning |
|-------|---------|
| `run_accession` | SRR/ERR/DRR run ID |
| `sample_alias` | GSM accession for GEO submissions |
| `sample_title` | GEO sample title, often condition and replicate |
| `library_strategy`, `library_layout` | e.g. `RNA-Seq`, `PAIRED` |
| `fastq_ftp` | `;`-separated FASTQ locations (one single-end, two paired) |
| `fastq_bytes`, `fastq_md5` | `;`-separated sizes and checksums, same order |
| `secondary_study_accession` | SRA study (`SRP…`); a SuperSeries can span several |

Group by `library_strategy:library_layout` and total the bytes:

```bash
awk -F'\t' 'NR>1 { n=split($10,b,";"); s=0; for (i=1;i<=n;i++) s+=b[i];
  k=$4":"$5; c[k]++; sz[k]+=s; t+=s }
  END { for (k in c) printf "%-22s %4d runs %8.1f GB\n", k, c[k], sz[k]/1e9;
        printf "%-22s %4d runs %8.1f GB\n", "TOTAL", NR-1, t/1e9 }' runs.tsv
```

Example (GSE110004): `RNA-Seq:PAIRED 42 runs 192.5 GB`, `RNA-Seq:SINGLE 7 runs
11.0 GB`, `TOTAL 49 runs 203.4 GB`. Present each group with run count, GSM range
(`GSM2976181-GSM2976187` when consecutive, else first GSM and a count) and size.

**NCBI alternative** if ENA has no record yet:
`esearch.fcgi?db=sra&term=<SRP or GSM accession>&retmax=1000&retmode=json`, then
`efetch.fcgi?db=sra&id=<comma-separated ids>&rettype=runinfo&retmode=csv`.
The runinfo CSV currently has no header row (if the first line starts with
`Run,`, it is one); columns in order: `Run, ReleaseDate, LoadDate, spots, bases,
spots_with_mates, avgLength, size_MB, AssemblyName, download_path, Experiment,
LibraryName, LibraryStrategy, LibrarySelection, LibrarySource, LibraryLayout,
InsertSize, InsertDev, Platform, Model, SRAStudy, BioProject, Study_Pubmed_id,
ProjectID, Sample, BioSample, SampleType, TaxID, ScientificName, SampleName, …`
(`SampleName` holds the GSM). Estimate size as `bases / 4` bytes. SRA search by
GSE fails for SuperSeries; use the BioProject route through ENA.

**DECISION POINT:** confirm which subset to download if there are several data types.

## Step 3: Download FASTQ Files

ENA is faster than SRA and already split into R1/R2. Filter `runs.tsv` to the
confirmed group, prefix each `fastq_ftp` entry with `https://` (e.g.
`https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR635/000/SRR6357070/SRR6357070_1.fastq.gz`),
and download into the user-selected directory, resuming partial files, four at a time:

```bash
dest=<fastq-dir>; mkdir -p "$dest"
awk -F'\t' 'NR>1 && $4=="RNA-Seq" && $5=="PAIRED" { n=split($9,u,";"); for (i=1;i<=n;i++) print "https://" u[i] }' runs.tsv \
  | xargs -n 1 -P 4 curl -fsSL -C - --retry 3 -O --output-dir "$dest"
```

(`--output-dir` needs curl 7.73+; otherwise run from inside `$dest`.) Re-running
resumes interrupted transfers. Verify checksums and re-download mismatches:

```bash
awk -F'\t' 'NR>1 { n=split($9,u,";"); split($11,m,";");
  for (i=1;i<=n;i++) { f=u[i]; sub(/.*\//,"",f); print m[i] "  " f } }' runs.tsv > "$dest/md5.txt"
(cd "$dest" && md5sum -c --ignore-missing md5.txt)   # macOS: compare against `md5 -r`
```

ENA names files `<run>_1.fastq.gz` / `<run>_2.fastq.gz` (paired) and
`<run>.fastq.gz` (single-end).

## Step 4: Generate Samplesheet

Map each run to a row using the [column specs](samplesheets.md#column-specs):

- **Files:** paired runs use `<run>_1.fastq.gz` and `<run>_2.fastq.gz`; single runs `<run>.fastq.gz` (or `<run>_1.fastq.gz`). Skip runs with missing files and say which.
- **Sample name:** default to the run accession; for readable names use the GSM (`sample_alias`) or a cleaned `sample_title` (letters, digits, underscores). Runs of one GSM share a sample name so rnaseq merges them.
- **Extra columns:** rnaseq `strandedness=auto`; atacseq groups replicates under a condition with `replicate` numbers from `sample_title`; sarek needs `patient` and `status` from the study metadata (ask the user).
- Use absolute paths and [validate](samplesheets.md#validate).

Report the sample count, suggested pipeline and genome, and confirm them (plus
any extra options) with the user. Then continue at SKILL.md Step 1 (Environment Check).

## Supported Pipelines

Suggest from the dominant `library_strategy` (upper-cased). ★ pipelines have
configs, samplesheet rules and docs here; others need manual setup from nf-core
docs. The same mapping is `pipeline_suggestions` in [config/genomes.yaml](config/genomes.yaml).

| Library Strategy | Suggested Pipeline | Support |
|------------------|--------------------|---------|
| RNA-Seq          | nf-core/rnaseq     | ★ Full  |
| ATAC-seq         | nf-core/atacseq    | ★ Full  |
| WGS/WXS          | nf-core/sarek      | ★ Full  |
| ChIP-seq         | nf-core/chipseq    | Manual  |
| Bisulfite-Seq/RRBS | nf-core/methylseq | Manual  |
| miRNA-Seq        | nf-core/smrnaseq   | Manual  |
| Amplicon         | nf-core/ampliseq   | Manual  |
| Hi-C             | nf-core/hic        | Manual  |

## Supported Organisms

| Organism | Genome | Notes |
|----------|--------|-------|
| Homo sapiens | GRCh38 | |
| Mus musculus | GRCm38 | iGenomes key; GRCm39 needs `--fasta`/`--gtf` |
| Saccharomyces cerevisiae | R64-1-1 | Yeast S288C |
| Drosophila melanogaster | BDGP6 | |
| Caenorhabditis elegans | WBcel235 | |
| Danio rerio | GRCz10 | iGenomes key; GRCz11 needs `--fasta`/`--gtf` |
| Arabidopsis thaliana | TAIR10 | |
| Rattus norvegicus | Rnor_6.0 | |

More in [config/genomes.yaml](config/genomes.yaml); see
[reference genomes](reference-genomes.md) for which builds are iGenomes keys.
If the organism is not mapped, ask the user for the reference and pass
`--fasta` and `--gtf`.

## Complete Example

Reanalyze GSE110004 (yeast RNA-seq):

1. GDS esearch/esummary: SuperSeries, *Saccharomyces cerevisiae* (suggest `R64-1-1`), 49 samples, BioProject `PRJNA432544`.
2. ENA file report: `RNA-Seq:PAIRED` (42 runs, ~192 GB) and `RNA-Seq:SINGLE` (7 runs, ~11 GB).
3. User picks `RNA-Seq:PAIRED`; download the 84 FASTQ files and verify MD5s.
4. Build an rnaseq samplesheet with `strandedness=auto`, validate, continue at SKILL.md Step 1.

## Troubleshooting

- **ENA download fails:** install the SRA Toolkit through the user's package
  environment, `prefetch` the run, convert with `fasterq-dump --split-files`
  into the user-selected destination, and `gzip`.
- **No SRA runs:** some GEO datasets have only processed data. No `bioproject`,
  no BioProject link, and an ENA report with only a header means no raw data in SRA.
- **SuperSeries:** groups several SubSeries; its umbrella BioProject (e.g.
  GSE110004 → PRJNA432544) returns runs from every SubSeries, possibly under
  several SRA studies (`secondary_study_accession`).
