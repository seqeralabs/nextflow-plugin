<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# nf-test Plugin Ecosystem

**Always prefer nf-test plugins over custom file parsing.** They handle compressed files, indices and malformed records that manual line splitting, header parsing or magic-byte checks miss. Load only the plugins a suite needs, and use `with()` blocks for several assertions on one file.

Catalog: https://plugins.nf-test.com/ — docs: https://www.nf-test.com/docs/plugins/using-plugins/

## Setup

```groovy
// nf-test.config
config {
    plugins {
        load "nft-utils@0.0.9"
        load "nft-vcf@1.0.7"
        load "nft-bam@0.6.1"
        // custom repository or local JAR:
        // repository "https://github.com/my-org/nf-test-plugins/blob/main/plugins.json"
        // load "my-custom-plugin@1.0.0"
        // loadFromFile userProvidedPluginJar
    }
}
```

- CLI alternative: `nf-test test --plugins nft-vcf@1.0.7:nft-bam@0.6.1` (colon-separated).
- nf-test downloads and caches plugins, but the download is not safe in parallel: run `nf-test update-plugins` before parallel or CI runs. `nf-test clean` clears a corrupted cache.

## nft-vcf (v1.0.7) — VCF

Adds `path(...).vcf` (HTSJDK-based). Source: https://github.com/seppinho/nft-vcf

```groovy
with(path(process.out.vcf[0][1]).vcf) {
    assert chromosomes == ['20'] as Set   // Set of names; `chromosome` = first one
    assert sampleCount == 51
    assert phased
    assert variantCount == 7824
    assert variantsMD5 == "expected_md5"  // variants only, ideal for regression tests
}
```

| Task | Instead of manual parsing, use |
|------|-------------------------------|
| Header | `vcf.header` (HTSJDK `VCFHeader`), e.g. `.getColumnCount()` |
| Summary | `vcf.summary` |
| One variant | `vcf.getVariant("chr20", 123)` (HTSJDK `VariantContext`: `getContig()`, `getHetCount()`, `getAttribute("AF")`) |
| All / first n variants | `vcf.variants`, `vcf.getVariants(100)`, `vcf.getVariantsAsStrings(100)` |
| Range | `vcf.getVariantsByRange("chr20", 1, 10000)` (needs an index: `vcf.createIndex()`) |
| INFO field | `vcf.getInfoTag("AF", "chr20", 123)`, `vcf.getInfoR2("chr20", 1)` |

## nft-bam (v0.6.1) — BAM/CRAM

Adds `path(process.out.bam[0][1]).bam`. API: https://nvnieuwk.github.io/nft-bam

## nft-utils (v0.0.9)

Path extensions (`md5`, `json`, `yaml`, `lines`, `linesGzip`), snapshot helpers, file collection, output sanitization and nf-core module dependencies. See [nft-utils.md](nft-utils.md).

## Others

`nft-fasta@1.0.0` (FASTA), `nft-fastq@0.1.0` (FASTQ), and nft-compress, nft-csv (CSV/TSV), nft-anndata (h5ad), nft-tiff, nft-parquet. Check the catalog for current versions and APIs.
