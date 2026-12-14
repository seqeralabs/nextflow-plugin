---
name: nf-pipeline-design
description: >
  Make sure to use this skill whenever you are designing, writing, reviewing,
  or refactoring a Nextflow DSL2 pipeline with a focus on STRUCTURE — the
  shape of `main.nf`, where subworkflows belong, when something is a module
  vs. an operator, how channels and metadata flow. Trigger phrases include
  "design a pipeline", "structure my Nextflow code", "review main.nf",
  "refactor this workflow", "is this a module or a subworkflow", "where does
  this logic belong", "clean up AI-generated Nextflow", "make this more
  cloud-efficient", "module boundary", "subworkflow boundary", "channel
  shape", "tuple shape", "operator vs module". Also use it to analyze how an
  existing pipeline is organized — processes, modules, subworkflows, channels
  and data flow — when the user asks how a pipeline works or before changing
  it. Use this skill before writing any new `.nf` file in an unfamiliar layout.
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. Establish the
pipeline, input data and execution environment from their request or current
context. Use user-selected locations for files and results. Consult companion
skills, bundled references and optional helpers by name when available.

For Seqera operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) connection reference. Any `platform_*` examples
describe API operations. Discover their exact names and parameter schemas with
`search_seqera_api`, then invoke `call_seqera_api` using those schemas. The host
manages OAuth for the connected MCP server.

# Rules for a clean Nextflow pipeline

## Companion skills

When a structural decision depends on a non-structural one, chain to:

- `find-alternative-tools` — tool choice at a branch
- `search-existing-modules` — reuse vs author a module
- [parameter triage](../nextflow-schema/references/triage-pipeline-parameters/README.md) — param schema before `main.nf`

## Canonical Nextflow baseline

Target **Nextflow 26.04+** for new pipelines unless the user asks for an older runtime. When this skill, older nf-core examples, or model memory disagree with the current Seqera / Nextflow docs, the docs win.

Defaults for new code:

- pass the **strict syntax parser** (default in 26.04+; do not set `NXF_SYNTAX_PARSER=v2` there — for transitional 25.04 / 25.10 validation, do set it so `nextflow lint` and tests exercise the strict parser)
- set `nextflow.enable.types = true` in every `.nf` script that defines typed processes or workflows; keep typed and legacy definitions in separate scripts (the flag does not allow mixing them in one script)
- use typed `params {}` blocks, lowercase `channel.*` factories, and typed `input:` / `output:` / `topic:` sections
- avoid `.out` in typed workflows; assign call returns to variables
- do not add deprecated `nextflow.enable.dsl` or `nextflow.enable.strict` flags

Sources to check when updating this section: [strict syntax](https://docs.seqera.io/nextflow/strict-syntax), [feature flags](https://docs.seqera.io/nextflow/reference/feature-flags), [workflows and outputs](https://docs.seqera.io/nextflow/workflow), [modules](https://docs.seqera.io/nextflow/module).

## Verification — always run checks before finishing

At minimum, run **`nextflow lint` on the user-selected pipeline sources** with the target Nextflow version. It catches deprecated DSL1 forms, disallowed Groovy, `Channel.*`, `import` statements, implicit `${PWD}` env refs and other strict-syntax violations. Review what the lint formatter will change before applying it.

Then review the pipeline against rules NF001–NF052 in the [structural review checklist](references/structural-review-checklist.md), and run any repository validators (nf-core lint, nf-test). A clean lint does not prove good design — umbrella subworkflow names, vague variable names, hardcoded `meta.*` fields, module heft, hardcoded optional args, complex arg strings in `main.nf`, and unnecessary Python wrappers still need review against the rules below.

## Pipeline layout

Separate entrypoint orchestration, reusable workflow composition, and individual compute processes. Keep configuration, helper commands, tests and supporting data distinct where that helps the user's project, without imposing a layout. For the canonical layout see https://nf-co.re/docs/contributing/pipelines/pipeline_file_structure.

## Reference-pipeline patterns to copy

Mine **strict-syntax-clean nf-core pipelines** — pinned versions that lint with zero strict-parser errors. The [`nf-core/strict-syntax-health`](https://github.com/nf-core/strict-syntax-health) dashboard tracks which tags and dev commits are clean. Examples: `nf-core/rnaseq`, `nf-core/ampliseq`, `nf-core/demo`, `nf-core/raredisease`, `nf-core/pixelator` (catalog: https://nf-co.re/pipelines). Copy their shape (entrypoint → workflow → subworkflow → module), not stale config flags, deprecated strict-mode flags, or older topic/version patterns. Recurring patterns:

- `main.nf` imports the main workflow plus initialization/completion helpers and calls them from a short entry workflow.
- Initialization owns parameter validation, run summaries, samplesheet parsing, reference setup and profile checks. Completion owns MultiQC/report assembly, versions collation and final run metadata.
- Samplesheets become typed channel shapes at the boundary (`samplesheetToList` from `plugin/nf-schema` or utility subworkflows); ad-hoc CSV parsing does not leak into modules.
- Cross-cutting streams use topic channels: `channel.topic('versions')`, `channel.topic('multiqc_files')`.
- Newer pipelines use a top-level `output {}` block; older ones use config-driven `publishDir`. Follow the existing convention when contributing; prefer workflow outputs for new strict-syntax code.
- Import only the plugin helpers you call (`nf-schema`, `nf-core-utils`) and call validation near the entrypoint.

## `main.nf`: keep the entrypoint thin

Reading `main.nf` top-to-bottom should tell you the pipeline inputs, every analysis stage, and the high-level outputs, without descending into implementation. Read https://docs.seqera.io/nextflow/workflow when touching workflow structure, `take:`, `emit:`, outputs or entry workflow behavior.

Organize it in two sections:

- **Setup** — validate parameters and expose every used parameter as an explicit channel or value with a descriptive, pipeline-adapted name (`protein_sequence_to_be_folded`, not `fasta`; `ch_template_hits`, not `hits`; `folding_model_name`, not `model`).
- **Run** — call named subworkflows, with comments that explain the analysis stage (not the syntax).

Rules:

- Ideally call only subworkflows. Keep operator chains, channel manipulation and general-purpose Groovy out; they obscure the story.
- No tool-specific argument construction and no branching hidden in process `when:`.
- Read `params.*` only in setup; pass values on as explicit inputs. Use the typed `params` block where strict syntax is supported.
- Keep pipeline-specific validation near the entrypoint or schema, not scattered through modules.

```nextflow
nextflow.enable.types = true

workflow {
    // ----------------------------
    // Parameter setup
    // ----------------------------
    ch_input_sequences = channel.fromPath(params.input, checkIfExists: true)
    folding_model_name = params.model_name

    // ----------------------------
    // Pipeline run
    // ----------------------------
    /*
    Normalize and validate raw sequences so folding consumes one channel shape.
    PREPARE_INPUTS has a single emit, so the return value is that channel.
    */
    ch_fold_ready = PREPARE_INPUTS(ch_input_sequences)

    /*
    Run final structure prediction with the selected folding model.
    RUN_FOLDING has multiple emits (predictions, metrics), so use named access.
    */
    folding = RUN_FOLDING(ch_fold_ready, folding_model_name)

    /*
    Gather predictions into the final reports and publish them.
    */
    COLLECT_REPORTS(folding.predictions)
}
```

In classic DSL2 the calls stand alone and outputs are read by name from `.out`: `PREPARE_INPUTS(ch_input_sequences)` then `RUN_FOLDING(PREPARE_INPUTS.out.fold_inputs, folding_model_name)`. Legacy workflow bodies calling typed processes may still use `.out`, but new typed code should not.

## Subworkflows: own the glue logic

Subworkflows hold most pipeline-specific dataflow: channel reshaping, joining metadata and files, grouping, branching, choosing between execution paths, and adapting one module interface to another. This is the level for heavy operator use. Before writing operator-heavy logic, read the docs rather than relying on memory — [typed operators](https://docs.seqera.io/nextflow/reference/operator-typed), [legacy operators](https://docs.seqera.io/nextflow/reference/operator) — and pick the operators that fit (`map`, `filter`, `join`, `mix`, `combine`, `branch`, `collect`, `flatMap`, `reduce`, grouping operators). For nf-core subworkflow conventions and minimum size see https://nf-co.re/docs/guidelines/components/subworkflows.

Rules:

- Shape: channel manipulation → module execution → optional output reshaping.
- Declare `take:` and `emit:`; emit named outputs and consume them by name, not by position.
- A subworkflow runs **one module per execution path** and is named for that operation (`GET_TEMPLATES`, `RUN_MSA`, `FOLDING_MODEL_INFERENCE`), not a vague bucket (`FOLDING_PIPELINE`, `RUN_PIPELINE_STAGE_2`). This keeps `main.nf` informative.
- Subworkflows own branching. Branch with workflow-level `if/else`, `filter` or `branch`, not process `when:`. Select interchangeable tools on an explicit input such as `model_name`, not inside scripts or directives. Read https://docs.seqera.io/nextflow/strict-syntax before implementing branching.

```nextflow
workflow RUN_FOLDING {
    take:
    ch_fold_inputs
    model_name

    main:
    if( model_name == 'boltz' ) {
        ch_predictions = BOLTZ_PREDICT(ch_fold_inputs).predictions
    }
    else if( model_name == 'openfold3' ) {
        ch_predictions = OPENFOLD3_PREDICT(ch_fold_inputs).predictions
    }
    else {
        error "Unsupported model_name: ${model_name}"
    }

    emit:
    predictions = ch_predictions
}
```

Versions are not threaded through here; modules emit to the `versions` topic (below).

### `channel.empty()` only for genuinely optional branches

Do not seed routine dataflow with `channel.empty()`, and never thread `ch_versions = channel.empty(); ch_versions = ch_versions.mix(...)` in new code. Use it only when a branch is genuinely optional and consumers handle zero emissions; document why zero emissions are valid. Never use it as a silent fallback for missing data — if a process should always produce output, let it fail.

```nextflow
main:
if (run_qc) {
    ch_reports = FASTQC(ch_reads).reports
} else {
    ch_reports = channel.empty()
}
```

### Cloud execution cost

On the cloud each module execution is a scheduled task: it is submitted to a batch queue, may wait for resources, and adds overhead even for trivial glue. Channel operators and light workflow-level Groovy run on the head job with no extra submission. So do not create a module just to rename fields, regroup tuples, merge metadata, or route to a branch — use operators, workflow-level `if/else`, and light Groovy in subworkflows.

### Versions topic channel

Each module emits tool versions to a `versions` topic, and the entry workflow subscribes once. This replaces threading `ch_versions` through every subworkflow with `mix()`; subworkflows no longer declare a `versions` output.

Typed processes (26.04+) use a separate `topic:` section with `>>`; the runtime attaches the process name, so the tuple is `(tool, version)`. Use `eval(...)` when the version is dynamic, or a static string when it is pinned at authoring time:

```nextflow
topic:
tuple('samtools', eval('samtools --version | head -1')) >> 'versions'
tuple('awk', '5.1') >> 'versions'
```

```nextflow
channel.topic('versions')
    .unique()
    .map { tool, version -> "${tool}: ${version}" }
    .collectFile(
        name: 'software_versions.yml',
        storeDir: "${params.outdir}/pipeline_info",
        newLine: true,
        sort: true,
    )
```

Classic DSL2 puts the topic inside `output:` and includes the process name (`val` instead of `eval` for static versions):

```nextflow
tuple val("${task.process}"), val('samtools'), eval("samtools --version | head -1 | sed 's/samtools //'"), topic: versions
```

The classic subscriber maps `process, tool, version` to the short process name (`process[process.lastIndexOf(':') + 1..-1]`), `groupTuple(by: 0)`, dedups and joins per process before `collectFile`.

- **Deadlock rule:** a process that consumes a topic must not emit to it. The versions pattern is safe because only `collectFile()` in the entry workflow consumes it.
- **Backwards compatibility:** during the nf-core transition, legacy `path "versions.yml", emit: versions` modules and topic modules can coexist; the entry workflow can branch on `instanceof Path`. New code always uses the topic.

## Modules: keep them atomic and predictable

Modules are the unit of heavy computation and the main reuse boundary. Before writing them, read https://docs.seqera.io/nextflow/module and https://nf-co.re/docs/guidelines/components/modules. A good module is small, explicit, easy to test and containerize, and boring to read: one tool invocation or one tightly coupled subcommand. No "do everything" modules without a real runtime or I/O reason.

Rules:

- Required files go in `input:`; required non-file arguments come through explicit value inputs.
- Optional tool arguments come from `task.ext.args` set in `modules.config`, not hardcoded in `main.nf`.
- Never read `params.*` and never hardcode custom `meta.*` fields in a reusable module.
- Move structured state with tuples and meta maps, not JSON sidecars.
- Keep module and channel naming consistent and predictable.
- No lightweight data reshaping in modules.

### Registry modules and single-module validation

Nextflow 26.04+ manages registry modules with `nextflow module`. Before composing a pipeline:

1. Search by capability, not a guessed name: `nextflow module search "FASTQ quality control"`
2. Inspect the contract and run template: `nextflow module view nf-core/fastqc`
3. Run it directly with `nextflow module run`, using the module identifier, a user-provided test input and the chosen output destination, following the arguments `view` shows.
4. Compose subworkflows only after every candidate module is validated.

Never write a wrapper workflow to test one registry module or to recover from missing arguments. If `module run` fails, compare your command with `module view`, fix it, and rerun directly. Wrapper workflows are for composing validated modules.

Include registry modules with registry syntax unless you intentionally vendor or patch them; resolve vendored or project-owned modules from the user's source files:

```nextflow
include { FASTQC } from 'nf-core/fastqc'
```

### Fan-out: raw outputs in modules, shaping in subworkflows

When a module splits one input into many outputs, emit raw files and attach caller-specific metadata in the subworkflow. Attaching parent metadata inside the module couples it to one caller.

```nextflow
process SPLIT_FASTA {
    input:
    fasta: Path

    output:
    records: Set<Path> = files("*.fa")

    script:
    """
    split_fasta.py --input ${fasta}
    """
}

workflow SPLIT_INPUT_FASTA {
    take:
    ch_fasta

    main:
    ch_records = SPLIT_FASTA(ch_fasta)
        .flatten()
        .map { record -> tuple([id: record.baseName], record) }

    emit:
    records = ch_records
}
```

### `stageAs` to avoid filename collisions

When a process receives files that may share a name (e.g. indexes from different upstream tasks), staging fails. Give each input set a distinct staging pattern (original names, stable prefixes, or indexed patterns) chosen from the real input cardinality, and pass the staged references to the command. Typed processes express this in the `stage:` section. Check the installed version's `stageAs` docs before changing patterns.

### Fail loudly

If a module should produce an output, let it fail when it is missing. Do not return placeholder files, swallow exit codes, or emit empty channels in place of logic. Use optional outputs only when absence is a valid, expected result.

### Tag every per-sample process

`tag "${meta.id}"` turns `FORMAT_FASTA (1)` into `FORMAT_FASTA (sample_42)` in logs and the Nextflow Platform run view. Tag every per-sample or per-record process with the most readable identifier (`meta.id`, file base name, or a combination).

### `errorStrategy`: in config, not modules

Module directives can be overridden with `withName:`, but scattered retry policy has no single place to read or tune. Set one global policy in the shared process configuration:

```groovy
process {
    errorStrategy = { task.exitStatus in ((130..145) + 104) ? 'retry' : 'terminate' }
    maxRetries    = 1
}
```

130–145 are signal-derived codes (128 + signal: 130 SIGINT, 137 SIGKILL — usually OOM, 143 SIGTERM); 104 is ECONNRESET, common on preempted spot instances. Many bioinformatics tools exit `1` for every failure, so retrying on `1` would mask deterministic failures (bad input, missing reference); handle tool-specific transient codes with a targeted `withName:` override instead of widening the rule. Declare `errorStrategy` in a module only for a well-understood, non-transient failure mode (e.g. a download that should `ignore` 404s), with a comment explaining why.

### `stub:` blocks — but never verify with `-stub-run`

Include a `stub:` that touches the declared outputs (see the example below). **Never use `-stub-run` as verification**: it only checks that outputs are declared. Switching to stubs because the code, container or workflow fails hides the bug; diagnose the script, container or input instead. Invest in a minimal synthetic dataset that runs the full pipeline end-to-end in under 5 minutes.

### Example module (typed process — Nextflow 26.04+)

```nextflow
nextflow.enable.types = true

process FORMAT_FASTA {
    tag "${meta.id}"
    label 'process_low'
    container 'quay.io/biocontainers/format-fasta:1.0.0--py310h1234567_0'

    input:
    tuple(meta: Map, fasta: Path)

    output:
    formatted = tuple(meta, file("*.fa"))

    topic:
    tuple('format_fasta', eval('format_fasta.py --version')) >> 'versions'

    script:
    def args   = task.ext.args ?: ''
    def prefix = task.ext.prefix ?: meta.id
    """
    format_fasta.py \
        ${args} \
        --input ${fasta} \
        --output ${prefix}.fa
    """

    stub:
    def prefix = task.ext.prefix ?: meta.id
    """
    touch ${prefix}.fa
    """
}
```

Classic DSL2 differs only in the I/O blocks (no `topic:` section, no feature flag):

```nextflow
input:
tuple val(meta), path(fasta)

output:
tuple val(meta), path("*.fa"), emit: fasta
tuple val("${task.process}"), val('format_fasta'), eval("format_fasta.py --version"), topic: versions
```

Typed-process rules:

- **Inputs**: `name: Type` — `fasta: Path`, `kmer_size: Integer`, `meta: Map`; tuples as `tuple(meta: Map, fasta: Path)`.
- **Outputs**: `name = expression` (optionally typed, `result: Path = file("*.txt")`); the name is the output accessor.
- **`topic:`** is separate from `output:`; emit with `tuple(...) >> 'topic_name'`.
- **`stage:`** replaces the `stageAs:` qualifier (`stageAs files, user_staging_pattern`).
- **Collections**: `.collect()` produces a `List`-compatible bag, so inputs fed by it are `List<Path>`. Use `Set<Path>` only for `files("glob")` outputs.
- **No `.out`**: `result = MY_PROCESS(ch_input); result.bam`.
- **`nextflow.enable.types = true`** in every script with typed processes/workflows. For older transitional builds, verify the exact feature flag that version expects before lint/tests.

### Typed output access: `.name` vs direct

| Call | Outputs | Access |
|---|---|---|
| Process, 2+ named outputs | multiple | `r = MY_PROCESS(ch); r.bam; r.stats` |
| Process, 1 named output | one | `r = MY_PROCESS(ch)` is the channel; `.name` also works but is redundant |
| Subworkflow, 2+ emits | multiple | `r = MY_SUBWORKFLOW(ch); r.aligned; r.unmapped` |
| Subworkflow, 1 emit | one | `r = MY_SUBWORKFLOW(ch)` is the channel; **`.name` returns `null`** |

Getting this wrong leaves channels silently empty at runtime:

```nextflow
workflow VALIDATE_SEQUENCES {
    take:
    ch_records

    main:
    result = VALIDATE_SEQUENCE(ch_records)

    emit:
    sequences = result.validated
}

ch_validated = VALIDATE_SEQUENCES(ch_records).sequences  // WRONG: single emit, returns null
ch_validated = VALIDATE_SEQUENCES(ch_records)            // CORRECT
```

## Helper commands and containers

Many bad pipelines treat Nextflow as a Python application runner instead of a dataflow system.

When a script is needed, provide it as a project-owned helper command or module-owned binary using the packaging your execution environment supports; give it a shebang, make it executable, and call it by name (`format_fasta.py --input input.fa --output output.fa`). Avoid hardcoded host paths or runtimes absent from the task environment. Local availability does not prove a helper is packaged for remote executors. Module-owned binaries require `nextflow.enable.moduleBinaries = true` and, on cloud executors, Wave. This affects caching, portability and container fingerprints; see https://docs.seqera.io/wave/nextflow/bundle-scripts. For where scripts should live, see `nf-docker-scripts`.

### Container rule

Every module process declares an explicit `container` (`NF050`); the unit of reproducibility is a hashed, cacheable image, not a per-task package solve. Enable Docker (or Singularity, Podman) plus Wave in config — on HPC swap `docker` for `singularity` without editing modules:

```groovy
docker { enabled = true }
wave   { enabled = true }
```

[Wave](https://docs.seqera.io/wave) is recommended for new pipelines: it mirrors and caches the named image, handles private-registry auth, and gives each task a stable content-addressed fingerprint.

nf-core modules usually declare both `conda` and `container`. Wave's default priority `container,dockerfile,conda` uses the container. To build from the `conda` directive instead (see https://docs.seqera.io/nextflow/latest/wave#build-conda-based-containers):

```groovy
wave.strategy = ['conda']
wave.build.template = 'conda/pixi:v1'   // optional: multi-stage, ~30-50% smaller (Nextflow 26.04+)
```

## Compute-cost tuning

Every module process exposes a cost handle (`NF052`): preferably a `label` (`process_single`, `process_low`, `process_medium`, `process_high`, `process_high_memory`, `process_long`) mapped in config, or explicit `cpus` / `memory` / `time` / `machineType` / `accelerator`. Labels centralize cost control so one override scales a whole tier. Choosing the tier per module is a human call.

```groovy
process {
    withLabel: 'process_single' { cpus = 1;  memory = 1.GB;  time = 30.min }
    withLabel: 'process_low'    { cpus = 2;  memory = 6.GB;  time = 2.h    }
    withLabel: 'process_medium' { cpus = 6;  memory = 24.GB; time = 6.h    }
    withLabel: 'process_high'   { cpus = { 12 * task.attempt }; memory = { 64.GB * task.attempt }; time = 12.h }
}
```

On AWS Batch, Google Batch or Azure, add `machineType` per label in a site-specific config.

### `resourceLimits`

`resourceLimits` (24.04+) silently caps requests at a maximum, so retries that scale with `task.attempt` still run instead of failing with an impossible request (attempt 3 of `64.GB * task.attempt` asks 192 GB; with `memory: 128.GB` it runs at 128 GB). Declare it in config, never in modules — globally, per label if needed, and per profile:

```groovy
profiles {
    local { process.resourceLimits = [cpus: 8,  memory: 16.GB,  time: 24.h]  }
    cloud { process.resourceLimits = [cpus: 72, memory: 512.GB, time: 168.h] }
}
```

Match the largest available capacity: AWS Batch Forge `maxCpus` and largest instance memory; the largest Google Batch machine type; the per-job maximum on your HPC partition; or your laptop's hardware.

## Parameters and configuration

Read https://docs.seqera.io/nextflow/strict-syntax and https://nf-co.re/docs/guidelines/pipelines/requirements/parameters when naming or placing parameters.

- Define defaults once; use standard names (`--input`, `--outdir`, `--genome`) where they fit; don't invent new names for common concepts.
- Pass params from the entry workflow as explicit inputs; never read `params.*` in modules; don't build complex tool argument strings in `main.nf`.
- Use `-params-file` for large launch surfaces.
- Ship a `nextflow_schema.json` next to `main.nf` defining every `params.*` key with type, default and description (`NF051`). It drives `--help` and validates input before any task is submitted.

Validate with the `nf-schema` plugin. Schemas must be JSON Schema 2020-12 (`"$schema": "https://json-schema.org/draft/2020-12/schema"`, groups in `$defs` referenced from a top-level `allOf`), not draft-07 `definitions`.

```groovy
plugins { id 'nf-schema@2.7.2' }
```

```nextflow
include { validateParameters; paramsSummaryLog } from 'plugin/nf-schema'

workflow {
    validateParameters()
    log.info paramsSummaryLog(workflow)
    // ...
}
```

### `publishDir` vs `storeDir`

- **`publishDir`** copies or links outputs to a results directory after the task; the work directory stays the cache source of truth.
- **`storeDir`** is a persistent store: if outputs already exist there, the task is **skipped**. Use it only for expensive downloads or reference prep. Misused for regular outputs, Nextflow can never detect changed inputs.

**Avoid `cleanup = true` in development**: it deletes work files after a successful run, breaks `-resume`, and is unsupported for remote work directories. Use `nextflow clean` instead.

### Workflow outputs

For new 26.04+ pipelines, prefer workflow outputs to per-process `publishDir`. The entry workflow declares what to publish; a top-level `output {}` declares where and how:

```nextflow
workflow {
    main:
    align = ALIGN(ch_reads)
    quant = QUANT(align.bam)

    publish:
    alignments = align.bam
    counts     = quant.counts
}

output {
    directory params.outdir

    alignments {
        path params.alignments_destination
        mode 'copy'
    }
    counts {
        path params.quantification_destination
        index {
            path 'counts.csv'
            header true
        }
    }
}
```

This gives one source of truth for publishing, index files (CSV/JSON/YAML manifests usable as downstream samplesheets), per-sample `path` closures instead of filename parsing, conditional publishing (`sample.bam >> (params.save_bams ? params.alignments_destination : null)`), and lineage-store integration. Config-driven `publishDir` in `withName:` remains the current nf-core convention; follow it when contributing. Full syntax: https://docs.seqera.io/nextflow/workflow.

### Make published reports visible in Nextflow Platform

For a new pipeline, ship a `tower.yml` exposing its main human-readable outputs in the run's Reports tab by default (don't wait to be asked):

```yaml
reports:
  "multiqc_report.html":
    display: "MultiQC report"
  "*_summary.tsv":
    display: "Sample summary"
    mimeType: "text/tab-separated-values"
```

- Patterns must match published paths or filenames — not work-directory paths or `${params.outdir}` expressions. Quote globs containing `*`.
- Keep `display` specific; omit `mimeType` when the extension suffices.
- Previews support HTML, PDF, CSV, TSV and TXT; don't list large data files to fill the tab.
- Before declaring the pipeline ready, run it on representative data, confirm the reports exist in the published tree, and check every pattern against those paths. After a Platform launch, verify the workflow reports endpoint returns them.

## Use Nextflow primitives before reaching for Python

Use operators and workflow logic for joining tables or metadata, grouping samples, choosing branches, mixing channels, and carrying tuples and meta maps (see `RUN_FOLDING` above). If two lines of bash or a native operator solve it, use that. Do not:

- write Python (or any other language) for channel reshaping, branch selection or glue — e.g. an inline `python3 - <<'PY'` heredoc that dumps `meta.id`, the input path and `params.model_name` into `prepared.json`
- serialize everything to JSON
- unpack a directory into many file inputs when the tool accepts a directory
- copy, rewrite or recreate a staged `path` input inside the script

Pass directories as path inputs, and call genuinely needed helpers by name:

```nextflow
process SCORE_MSA_DIRECTORY {
    input:
    tuple val(meta), path(msa_directory)

    output:
    tuple val(meta), path("scores.json"), emit: scores

    script:
    """
    score_msa_directory --msa-dir ${msa_directory} --output scores.json
    """
}
```

Not `tuple val(meta), path(a3m_file), path(hhm_file), path(cs219_file), path(index_file)` passed as `--a3m ... --hhm ...`.

Inputs are staged into the task directory; use the input variable directly:

```nextflow
// Wrong
python3 -c "from pathlib import Path; Path('input.fa').write_text(Path('${fasta}').read_text())"
run_tool --input input.fa

// Correct
run_tool --input ${fasta}
```
