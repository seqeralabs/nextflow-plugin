---
name: build-nextflow-pipeline
description: >
  Plan and scaffold a new Nextflow DSL2 pipeline from source material —
  scripts, repositories, Jupyter/R notebooks, papers, or informal
  instructions. Drives the planning phases before any .nf code is written:
  mapping the data flow, critiquing it, shaping channels and metadata,
  scoping subworkflows, hunting for existing modules, and only then building
  containers and writing code. Use this skill whenever the user asks to
  "build a pipeline", "compose registry modules", "port this to Nextflow", "turn this notebook/repo/script
  into a pipeline", or otherwise wants to go from an existing body of work to
  a clean Nextflow pipeline. Pair with `nf-pipeline-design`, which owns the
  code-level rules (layout, main.nf, subworkflow/module shape); this skill
  owns the planning process that precedes them.
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. Establish the
pipeline, input data and execution environment from their request or context,
and use user-selected locations for files and results.

For Seqera operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference. `platform_*` examples
describe API operations: discover exact names and schemas with `search_seqera_api`,
then invoke `call_seqera_api`. The host manages OAuth for the connected MCP server.

# Build a Nextflow Pipeline

## Choose the construction path

- **Composing existing Registry modules:** read [registry composition](references/create-workflow/README.md) and follow its plan → approval → module validation → composition → end-to-end verification loop. For a single module, use `run-module`; no wrapper workflow.
- **Scripts, notebooks, repositories, papers or analysis descriptions:** follow the phases below. For Python, R or Jupyter source, also read the matching playbook: [Python](references/convert-python-script/README.md), [R](references/convert-r-script/README.md), [notebook](references/convert-jupyter-notebook/README.md).

Either way, read `nf-pipeline-design` first: it owns the code-level rules (`main.nf` shape, subworkflow/module boundaries, operators vs. modules, containers). This skill owns the planning that precedes them.

The phases are ordered; do not skip ahead. The most common failure is writing modules before the data flow is clear, which yields the original script transcribed into processes instead of a pipeline designed for parallel execution and reuse.

## Delegate bounded steps

When the host supports subagents, delegate steps that need only a tight input; otherwise run the companion skills sequentially.

| Step | Delegate? | Companion skill |
|---|---|---|
| Audit what the source material points at | Yes, one subagent | `audit-conversion-readiness` |
| Map the data flow | No, core planning | — |
| Triage parameters, draft `nextflow_schema.json` | Yes, one subagent | `nextflow-schema` |
| Design channels and metadata | No, needs the map | — |
| Compare alternatives (only if requested or the tool is blocked) | Optional | `find-alternative-tools` |
| Search for existing modules | Yes, one per tool, in parallel | `search-existing-modules` |
| Build and verify containers | Yes, one per tool, in parallel | `create-container` |
| Write `main.nf`, subworkflows, modules | No, synthesis | — |

Each delegated prompt contains the bounded task, the tight input (source paths, tool or step name) and committed constraints (executor, license limits, required containers) — not the conversation history. The main conversation orchestrates: builds the map with the user, collects subagent artifacts, and keeps the planning document coherent.

## Planning artifacts

Keep these in the user's chosen project locations (or in the conversation when file access is unavailable), respecting existing layout:

- **Planning document** — one living markdown file with sections: data flow map, samplesheet design, channels, subworkflow scoping and selected tools, alternative-tool rationale (if any), module sourcing, test inputs, container verification. Paste or link subagent outputs into the matching section.
- **`nextflow_schema.json`** — the parameter contract and source of truth. Drafted in Phase 1; augmented in Phase 3 with approved tool-choice `enum`s and tool arguments revealed by module search. Keep `nextflow.config` and the planning document in sync with every change.
- **`nextflow.config`** — mirrors schema defaults, declares profiles, loads `modules.config`.
- **`modules.config`** — plumbs surfaced parameters into `ext.args` per module (Phase 3).
- **Sample-sheet schema** — validates each samplesheet row at launch; separate from `nextflow_schema.json`, which validates parameters.
- **Test data** — a small representative input per heavy tool, identified in Phase 1, consumed by `create-container` in Phase 4.
- **`tower.yml`** — only when Platform reports are requested: map the primary published human-readable outputs to report entries and verify every pattern against a real run.

## Conversion contract

Audit external files, helper code, dependencies and notebook state. Run the source on a small representative fixture when possible and record expected scientific outputs before restructuring; if it cannot run, state that equivalence is unverified.

Preserve tested algorithms by wrapping them. Split only at meaningful, independently executable boundaries; file loading or a notebook cell alone does not justify a process. Preserve within-task threading and global/statistical operations. Validate the converted pipeline against the baseline with exact or format-aware/tolerance-based checks; compilation and lint alone do not establish equivalence.

Use output syntax supported by the selected Nextflow version and the project's publication contract; legacy `publishDir` examples are not a reason to undo workflow outputs.

## Phase 0 — Audit the source material

Source material often references unreachable data (lab NAS paths, private reference bundles) or helper code missing from the handover. Run `audit-conversion-readiness` first; it returns a blockers-first report (unreachable paths, missing tool code, tools with no distributable container) and one consolidated list of questions for the user. Fold the surviving references into Phase 1.

## Phase 1 — Map the data flow

Every later decision depends on this map. It must answer concretely:

- **Input data:** which data, in which format, from where, at what scale.
- **Parameters:** every knob with an observable effect on output (see below).
- **Each subworkflow, in order:** what it accomplishes and a one-sentence rationale (what invariant it establishes). If you can't say why it exists, it probably shouldn't.
- **Outputs:** files, reports, derived data, and who consumes them.

### The samplesheet is the input contract

A samplesheet (CSV/TSV) has one row per *sample*: the unit the pipeline processes in parallel. Decide what a sample is (a FASTQ pair, a patient, a protein, an image stack), which per-sample metadata is needed, and which inputs are global. Global inputs (reference genome, model checkpoint, blastdb) are parameters, not columns. Then draft the sample-sheet schema (required columns, allowed values, file-path patterns) for nf-schema to validate at launch.

### Design the parameter surface

Parameters are the pipeline's public API; renaming them later breaks configs, tests and docs. List every value in the source (script args, notebook cells, tool CLI flags, hard-coded constants, arguments buried in helpers) that affects output, then triage:

- **Surface as a parameter** — inputs, outdir, result-affecting thresholds, tool/algorithm choices, reference paths, and any tool flag discussed in the paper, README or notebook (k-mer size, model checkpoint, significance threshold).
- **Pin as an internal constant** — values that are part of the tool's own contract (fixed seed, internal format version); these may stay hardcoded in `ext.args`.
- **Profile, not param** — environment choices (executor, container engine, test inputs).

When in doubt, surface: removing an unused parameter is trivial, promoting a constant is a breaking change.

**Delegate when available** to `nextflow-schema` with the source material. It returns the triaged parameter list, a first-pass `nextflow_schema.json`, a `nextflow.config` skeleton and a **test-inputs manifest** (one minimal representative input per heavy tool). Review its uncertainty flags before accepting. Flag any heavy tool without a test input now, not in Phase 4.

Draft the schema before any `.nf` code; it is a first pass that later phases extend. Syntax references: [nf-schema specification](https://nextflow-io.github.io/nf-schema/latest/nextflow_schema/nextflow_schema_specification/), [config reference](https://docs.seqera.io/nextflow/config), [strict syntax](https://docs.seqera.io/nextflow/strict-syntax), [nf-core parameter conventions](https://nf-co.re/docs/guidelines/pipelines/requirements/parameters), [nf-core pipeline template](https://github.com/nf-core/tools/tree/master/nf_core/pipeline-template).

Minimal planning-stage schema (one group per user intent; add `reference_data` etc. the same way):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "my-pipeline parameters",
  "type": "object",
  "$defs": {
    "input_output_options": {
      "title": "Input/output options",
      "type": "object",
      "required": ["input", "outdir"],
      "properties": {
        "input": { "type": "string", "format": "file-path", "pattern": "^\\S+\\.csv$",
                   "description": "Samplesheet CSV describing the samples to process." },
        "outdir": { "type": "string", "format": "directory-path",
                    "description": "Directory where results are published." }
      }
    },
    "tool_arguments": {
      "title": "Important tool arguments",
      "type": "object",
      "properties": {
        "model_name": { "type": "string", "default": "boltz", "enum": ["boltz", "openfold3"],
                        "description": "Folding model for structure prediction." },
        "msa_kmer_size": { "type": "integer", "default": 15,
                           "description": "K-mer size for the MSA search; the method varies it per organism." }
      }
    }
  },
  "allOf": [
    { "$ref": "#/$defs/input_output_options" },
    { "$ref": "#/$defs/tool_arguments" }
  ]
}
```

`nextflow.config` mirrors the defaults and declares profiles; `modules.config` feeds surfaced values to modules through `ext.args`:

```groovy
// nextflow.config
plugins { id 'nf-schema' }

params {
    // mirrors nextflow_schema.json defaults — keep in sync
    input         = null
    outdir        = null
    model_name    = 'boltz'
    msa_kmer_size = 15
}

profiles {
    test        { /* user-selected test inputs and outdir */ }
    docker      { docker.enabled      = true }
    singularity { singularity.enabled = true }
}
// Include the project's modules.config using its actual reference.
```

```groovy
// modules.config
process {
    withName: 'RUN_MSA' {
        ext.args = { "--kmer-size ${params.msa_kmer_size}" }
    }
}
```

Rules for the draft:

- Every surfaced parameter has a type, default and description in the schema. Use `null` plus `required` for inputs the pipeline cannot run without, so validation fails at launch.
- Use pipeline-meaningful names (`protein_sequence_to_be_folded`, not `fasta`) and nf-core conventions where they exist (`--input`, `--outdir`, `--genome`).
- Group parameters in `$defs` by user intent; the grouping shapes the launch form and docs.
- Modules never read `params`; values reach them only via `ext.args` in `modules.config`.

### Critique the map

Stop and critique the map, ideally with the user:

- Does any step do more than one thing? Split it.
- Do steps exist only because the original was linear, but could run in parallel?
- Are trivially small steps that only make sense together better collapsed?
- Is the sample the right unit of parallelism, or should fan-out happen elsewhere?

A wrong map costs more to refactor than the first version cost to write.

## Phase 2 — Design channels and metadata

Once the map is accepted, write the channel design into the planning document (Phase 3 scopes from it; Phase 5 writes the `.map`/`.join` calls from it). Without writing subworkflows, outline:

- Each channel's **shape** (`tuple val(meta), path(x)`, `path(x)`, `val(x)`).
- Which channels **merge** (`join`, `combine`, `mix`) and on what key.
- Which steps run **per sample** (fan-out) vs. **across samples** (fan-in, e.g. a joint report).
- Where metadata is attached, augmented or consumed.

A short ASCII diagram or bullet list of transitions is enough.

### The cost-of-a-process rule

Each task carries scheduling, queue, container-pull and staging overhead. For tiny operations (reading a header, renaming, reshaping a CSV, merging metadata) use, in order of preference:

1. A Nextflow **operator** (`map`, `filter`, `join`, `branch`, `combine`, `collect`, `flatMap`, `groupTuple`, …).
2. A **Groovy function** at the subworkflow level.
3. **One module processing many files** (fan-in input, fan-out output).
4. A **per-file module** — last resort for cheap operations.

Conversely, parallelize **large** work (alignment, folding, variant calling, training) aggressively with per-sample modules; never batch it into one monster task.

## Phase 3 — Scope the subworkflows

Decide each subworkflow's boundary, still without `.nf` code. Each subworkflow:

- Expresses **one analysis step** ("run the MSA", "call variants"), not a bucket.
- Executes **one module per execution path**, choosing between interchangeable modules with workflow-level `if/else` (see `nf-pipeline-design`).
- Is laid out as channel reshaping → module call → optional output reshaping.
- **Harmonizes inputs** into exactly what the tool needs, so the module stays boring.

### Select tools without expanding scope

Use the tool the user requested or the source analysis requires. If none is specified, recommend one default and resolve license, compute and output-contract constraints first. Use `find-alternative-tools` only when the user asks for a comparison or the selected tool is blocked; research yields candidates, not authorization to implement them.

Add multiple tool branches only when the user requests or approves them. Then: put only implemented choices in the schema `enum` (config default aligned); select the tool in the subworkflow and reject unsupported choices explicitly; normalize inputs and outputs around the modules; verify each branch's command, container and outputs. Record the selected tool and rationale; a single-tool pipeline needs no alternative-tool parameter.

### Search for existing modules before writing one

For each selected tool, search in priority order:

1. **Nextflow Registry / nf-core modules** (https://nf-co.re/modules, `nf-core/modules`). Reuse or vendor; extend a near-fit rather than writing a new one.
2. **The source material** — an existing Dockerfile, conda env or containerized version.
3. **Online** — papers, preprints, GitHub, tool authors' recommended invocations.

**Delegate when available:** one `search-existing-modules` subagent per tool, in parallel, given the tool name, source path and any nf-core module hint. Each returns a verdict (reuse / vendor / write new) plus metadata for Phase 4; paste verdicts into "Module sourcing". If a verdict reveals tool arguments missing from the Phase 1 schema (e.g. a canonical `--kmer-size`), add them to `nextflow_schema.json` and `nextflow.config` now.

## Phase 4 — Build and test the container before writing module code

Most "Nextflow bugs" in ports are environment bugs (missing dependency, wrong version, missing reference data, different glibc). Catch them at the shell first:

1. Declare the environment (conda YAML, Dockerfile or image reference).
2. Build with [Wave](https://docs.seqera.io/wave).
3. Run the exact command planned for the module's `script:` block inside the container on a small real input.
4. Iterate until outputs, exit code and `stderr` are clean, with no silent empty files.

The module then becomes a thin wrapper around a command known to work.

**Delegate when available:** for each tool with a "vendor" or "write new" verdict, run one `create-container` subagent in parallel with the tool name and version, the target command (the verdict's `CANONICAL CLI`), that tool's test-input row (path, format, size, expected output shape) and committed constraints (executor, GPU, registry). Paste the verified image reference and working command into "Container verification". Skip tools reusing an nf-core module (containers already pinned) unless the image tag may have rotted.

## Phase 5 — Write the code

With the map, channel plan, subworkflow scoping and verified containers, writing `main.nf`, subworkflows and modules under `nf-pipeline-design` rules should be mechanical. If you find yourself making new design decisions mid-subworkflow, stop and update the plan first.

## Checklist before writing any `.nf` file

- [ ] Planning document has every section filled (alternatives only if requested)
- [ ] Data flow map critiqued, not just drafted
- [ ] "Sample" defined; sample-sheet schema drafted
- [ ] `nextflow_schema.json` has defaults and descriptions; tool-choice `enum` lists only approved implemented branches
- [ ] `nextflow.config` mirrors schema defaults and declares profiles; `modules.config` plumbs `ext.args`
- [ ] Channel shapes listed for every major transition
- [ ] Cheap operations assigned to operators/Groovy, expensive ones to modules
- [ ] Each subworkflow has a one-sentence rationale and a named tool (or approved branches)
- [ ] Module-search verdicts recorded for every tool
- [ ] Test inputs exist (or are specified) for every heavy tool
- [ ] Containers built and commands verified, with image references recorded
- [ ] `nf-pipeline-design` re-read

## Checklist before declaring the pipeline ready

- [ ] End-to-end run with representative data, outputs compared against the source baseline
- [ ] Primary report files exist in the published output tree
- [ ] `tower.yml` patterns match the actual published reports; after a Platform launch, the Reports tab lists the expected entries
