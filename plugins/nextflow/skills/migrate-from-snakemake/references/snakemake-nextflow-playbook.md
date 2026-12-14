<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# snakemake-nextflow-playbook

Command patterns for the migration loop in `SKILL.md`.

## Inventory

- Visualize before reading code (`--rulegraph` and `--dag` also accept `mermaid-js`):
  - `snakemake --rulegraph | dot -Tsvg > rulegraph.svg` — rule dependencies (best starting point)
  - `snakemake --dag | dot -Tsvg > dag.svg` — job-level DAG, shows per-sample fan-out
  - `snakemake --filegraph | dot -Tsvg > filegraph.svg` — file dependencies; reveals implicit inputs
- Find entry points (`Snakefile`, `*.smk`, includes), the wrappers/scripts/envs rules use, and existing tests and fixtures.
- List **implicit prerequisites**: inputs no rule produces (indexes, databases, genome dicts). Each needs an explicit Nextflow process or param.

## Verify environments before running

Run `conda search -c bioconda <pkg>` for every tool; check that multi-tool envs (bwa + samtools) solve together; on `osx-arm64` prefer latest stable over old pins; keep BioContainers/mulled fallbacks ready. See `nextflow-conda-troubleshooting.md`.

## Baseline and frame

Run Snakemake on a small deterministic dataset and record produced files, checksums of key artifacts and summary metrics. Then build the `main.nf` skeleton from the rulegraph, add `nextflow.config` params/resources/profiles, stub key processes so `-preview` compiles, and add processes for implicit prerequisites.

## Per-rule conversion

1. Search existing modules first; reuse and patch behavior deltas.
2. Otherwise write a local module with explicit I/O and a deterministic script.
3. Replace `snakemake.input`/`output`/`params` in `script:` code with CLI args.
4. Add or adjust `nf-test` coverage, then run the verification loop.
