---
name: migrate-from-snakemake
description: >
  Convert Snakemake workflows to idiomatic Nextflow DSL2 pipelines with a
  test-first, modular migration loop. Trigger: "snakemake to nextflow",
  "migrate from snakemake", "convert snakefile", "/migrate-from-snakemake".
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. Establish the
pipeline, input data and execution environment from their request or context,
and use user-selected locations for files and results.

For Seqera operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference. `platform_*` examples
describe API operations: discover exact names and schemas with `search_seqera_api`,
then invoke `call_seqera_api`. The host manages OAuth for the connected MCP server.

# Migrate from Snakemake to Nextflow

Convert a `Snakefile` / `*.smk` workflow to Nextflow DSL2 **incrementally**, preserving behavior with tests and golden outputs. Do not attempt a one-shot rewrite.

## Migration loop

### 0) Detect nf-core compliance requirements first

If the pipeline has `.nf-core.yml`, the user asks for nf-core compatibility, or `manifest.name = "nf-core/<name>"` is required, preserve the nf-core scaffolding. Bootstrap before any process exists:

- `.nf-core.yml` — `repository_type: pipeline`, `nf_core_version`, lint config
- `nextflow.config` — `manifest.name = "nf-core/<pipeline>"`, `manifest.version`, `manifest.nextflowVersion = "!>=24.04.0"`, a `params {}` block
- Resource and retry config — `process.errorStrategy`, label defaults (`process_low`, `process_medium`, `process_high`)
- Per-process `withName:` publication blocks for every process that emits files
- Subworkflows that declare inputs/outputs and emit a software-versions channel, fed by per-process `versions.yml`

Before declaring done, run `nf-core pipelines lint -k <keys> --json <file>` from the pipeline root, covering `nfcore_yml`, `nextflow_config`, `base_config`, `modules_config`, `local_component_structure`, `pipeline_todos`, `template_strings` and `merge_markers`. For full conventions, chain `maintain-nf-core-pipeline` and read its `nf-core-conventions.md`.

### 1) Establish the source of truth before edits

1. **Audit readiness** with `audit-conversion-readiness` over the Snakefile and config. Any `config[...]` key with no configfile entry, `script:`/`wrapper:` missing from the handover, or reference path on an unreachable mount blocks a baseline run.
2. **Inventory and visualize** the DAG (see the [playbook](references/snakemake-nextflow-playbook.md)); the rulegraph is the conversion roadmap: each node becomes a process, each edge a channel.
3. Run existing tests, then run Snakemake end-to-end on a small fixture.
4. Save expected outputs (checksums, row counts, key reports) as the baseline; if no tests exist, create regression checks from this run.

### 2) Convert tests early

Port behavior checks to `nf-test` as **spec tests** (core paths) and **regression tests** (known bugs). Start with a failing test when reproducing a migration bug.

### 3) Convert the top-level workflow first

Translate the main `Snakefile` into a `main.nf` + `nextflow.config` skeleton following the rulegraph. Map global config and DAG flow before rule details; keep process stubs minimal but executable so it compiles early. For non-trivial parameter surfaces, use [parameter triage](../nextflow-schema/references/triage-pipeline-parameters/README.md) before locking `nextflow.config`.

### 4) Decompose by responsibility

Included `*.smk` files → **subworkflows**; wrappers and rule bodies → **modules**, one logical operation each.

### 5) Prefer existing modules

For each wrapper/rule tool, run `search-existing-modules` first: it returns a verdict (reuse nf-core, vendor a community module, or a canonical invocation for a project-owned module). Patch only the local delta.

### 6) Wire dataflow explicitly

Wildcards become channel values (tuple/meta patterns); `expand()` fan-in maps to `.collect()` / `.toList()`. Keep every process's inputs and outputs explicit.

### 7) Iterate in small verified chunks

For each change: run targeted `nf-test`, `nextflow run <pipeline> -preview`, `nextflow lint`, then re-run the fixture and compare against the Snakemake baseline (file parity, checksums for deterministic artifacts, metric tolerances otherwise). On mismatch, add a regression test before patching.

## Snakemake → Nextflow mapping

| Snakemake | Nextflow DSL2 |
|---|---|
| `rule x:` | `process X {}` |
| `input:` / `output:` | `input:` / `output:` blocks |
| Wildcards (`{sample}`), `SAMPLES = [...]` | Samplesheet CSV (`params.samplesheet`) + `splitCsv` + `[id: row.sample]` meta tuples |
| `include: "foo.smk"` | Module or subworkflow imported per the project's existing organization |
| `wrapper:` | nf-core module or local module |
| `conda:` / `container:` | `conda` / `container` directives (verify versions for the target platform) |
| `threads:` / `resources:` | `cpus` + `task.cpus`; `memory`, `time`, `disk` directives |
| `configfile:` | `params` in `nextflow.config` |
| `rule all:` targets | Workflow outputs / reachable DAG |
| `script:` with `snakemake.*` objects | Script with CLI args (see below) |
| Pre-built indexes (assumed) | Explicit INDEX process before alignment |
| `snakemake --dag/--rulegraph` | `nextflow run <pipeline> -preview` |

## Common pitfalls

**Version pins.** Tutorial and wrapper pins often don't exist on every platform. Never copy them blindly: check with `conda search -c bioconda <pkg>` for the target (`osx-arm64`, `linux-64`), prefer current stable versions (e.g. `bioconda::bwa=0.7.19`, not `0.7.17`), and fall back to a container (BioContainers mulled images for tool bundles like bwa + samtools). See [conda troubleshooting](references/nextflow-conda-troubleshooting.md).

**Implicit prerequisites.** Any file in an `input:` that no rule produces must become an explicit process or param: aligner indexes (BWA, Bowtie2, STAR, HISAT2) wired before alignment; `samtools faidx` / `dict` / `picard CreateSequenceDictionary` when tools need `.fai`/`.dict`; BLAST/Kraken2 databases built, downloaded, or accepted as params.

**`script:` blocks.** `snakemake.input`, `.output`, `.params`, `.threads` don't exist in Nextflow. Convert to CLI arguments: inputs to positional or `argparse` args, outputs to args or fixed names in the process script, `threads` to `task.cpus`, params to named args or environment variables.

## Delivery checklist

- [ ] Baseline Snakemake run captured on fixture data
- [ ] Spec and regression tests exist
- [ ] Main workflow compiles (`nextflow run <pipeline> -preview`) and `nextflow lint` passes
- [ ] Rule groups split into subworkflows/modules, with module reuse attempted first
- [ ] Migrated outputs compared to the baseline; migration notes document known deltas

## References

- [snakemake-nextflow-playbook.md](references/snakemake-nextflow-playbook.md) — DAG inventory commands and per-rule conversion flow
- [snakemake-writing-workflows.md](references/snakemake-writing-workflows.md) — Snakefile grammar checklist for the inventory
- [snakemake-rules-core.md](references/snakemake-rules-core.md) — rule semantics (wildcards, resources, aggregation)
- [snakemake-testing-unit-tests.md](references/snakemake-testing-unit-tests.md) — baseline test generation and porting to nf-test
- [nextflow-conda-troubleshooting.md](references/nextflow-conda-troubleshooting.md) — conda failures, platform checks, container fallbacks
