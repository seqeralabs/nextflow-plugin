---
name: nextflow-schema
description: >
  Generate canonical nextflow_schema.json, optional nextflow_schema.minimal.json,
  and sample sheet schema files for Nextflow pipelines. Use when user asks to create,
  update, or validate a pipeline parameter schema or sample sheet schema. Covers type
  inference, parameter grouping, nf-core conventions, Launchpad minimal-form guidance,
  nf-schema v2 (JSON Schema 2020-12) compliance, source-material parameter triage,
  and migration from nf-validation or draft-07 schemas.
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


# Generating Nextflow Schema

Generate canonical and Launchpad-oriented minimal schema files for Nextflow pipelines.

## When to Use

- Generate `nextflow_schema.json` from `nextflow.config`, or add parameters to an existing schema
- Generate a reduced Launchpad form schema (`nextflow_schema.minimal.json`)
- Create or update a sample sheet schema (`schema_input.json`)
- Validate schema structure
- Migrate from nf-validation or draft-07 to nf-schema v2 (2020-12)
- Decide which parameters to expose from raw source material (scripts, notebooks, papers, CLI docs)

## References

- [Schema specification](references/schema-specification.md) — nf-schema keys (`format`, `exists`, `schema`, `uniqueEntries`, ...)
- [Minimal Launchpad schema](references/minimal-launchpad-schema.md) — when and how to generate `nextflow_schema.minimal.json`
- [Sample sheet specification](references/sample-sheet-specification.md) — `schema_input.json` structure, `meta`, example
- [Parameter triage](references/triage-pipeline-parameters/README.md) — deriving parameters from source material
- [Schema migration](references/nf-schema-migration/README.md) — nf-validation/draft-07 to nf-schema v2
- Upstream: <https://nextflow-io.github.io/nf-schema/>

## Parameters from raw source material

When there is no `nextflow.config` yet, read [parameter triage](references/triage-pipeline-parameters/README.md) first; it produces the source audit, schema, config outline and representative test-input manifest. Scan exhaustively: CLI flags and defaults of wrapped tools, hard-coded constants, config files the authors loaded, non-trivial keyword defaults, reference data paths, and any value the paper or README mentions in prose.

Classify each value: **surface** (user would change it: inputs, outputs, thresholds, tool/algorithm choices, reference paths), **pin** (tool-internal contract, e.g. fixed reproducibility seed), or **profile** (environment-dependent: executor, container engine, test paths). When in doubt, surface: promoting a constant later is a breaking change; removing an unused parameter is trivial.

Before writing the schema, produce an audit table so the reviewer can check each call:

| Name | Source | Default | Type | Decision | Rationale |
|------|--------|---------|------|----------|-----------|
| `msa_kmer_size` | `run_msa.sh:12` | 15 | integer | **surface** | Paper §2.3 varies this per organism |
| `random_seed` | `fold.py:4` | 42 | integer | **pin** | Fixed for reproducibility |

## Workflow

1. **Choose target output** — canonical only, or canonical + minimal Launchpad schema.
2. **Extract params** — parse all `params {}` from `nextflow.config`.
3. **Determine types** — see Type Mapping.
4. **Write descriptions** — one-sentence `description`; longer `help_text` where needed.
5. **Group parameters** — logical `$defs` groups.
6. **Mark required** — params with `null` default are candidates.
7. **Add validation** — patterns, enums, formats, min/max.
8. **Validate** — valid JSON Schema 2020-12.
9. **If minimal requested** — derive `nextflow_schema.minimal.json` from the canonical schema and keep both aligned.

## Minimal Launchpad schema

`nextflow_schema.json` is always the source of truth; generate it first and never replace it. Create a minimal schema only when the user explicitly wants a reduced Launchpad form ("minimal schema", "fewer Launchpad fields", "cloud launch form cleanup"), then read [minimal-launchpad-schema.md](references/minimal-launchpad-schema.md). Key points:

- Keep `input` and `outdir` explicit so users can set cloud-safe destinations.
- The filename is not auto-discovered: select its repository path (Launchpad `schemaName`) or upload it in Platform.
- A minimal schema does not reset stale Launchpad saved defaults; keep schema and saved defaults in sync.
- `tower.yml` report/timeline/trace settings do not configure runtime output (`params.outdir`, work/output paths).

## Schema Structure

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://raw.githubusercontent.com/<org>/<pipeline>/master/nextflow_schema.json",
  "title": "<org>/<pipeline> pipeline parameters",
  "description": "Pipeline description",
  "type": "object",
  "$defs": {
    "input_output_options": {
      "title": "Input/output options",
      "type": "object",
      "fa_icon": "fas fa-terminal",
      "description": "Define where the pipeline should find input data and save output data.",
      "required": ["input", "outdir"],
      "properties": {
        "input": {
          "type": "string",
          "format": "file-path",
          "exists": true,
          "mimetype": "text/csv",
          "pattern": "^\\S+\\.(csv|tsv|yaml|json)$",
          "schema": "schema_input.json",
          "description": "Path to input samplesheet.",
          "fa_icon": "fas fa-file-csv"
        },
        "outdir": {
          "type": "string",
          "format": "directory-path",
          "description": "Output directory for results.",
          "fa_icon": "fas fa-folder-open"
        }
      }
    }
  },
  "allOf": [
    { "$ref": "#/$defs/input_output_options" }
  ]
}
```

## Type Mapping

| Nextflow default | JSON Schema type | Notes |
|-----------------|-----------------|-------|
| `null` | `"string"` | Usually required; add `format` if path-like; omit `default` |
| `'string'` | `"string"` | Check comments for enum hints |
| `42` | `"integer"` | Add `minimum`/`maximum` if sensible |
| `3.14` | `"number"` | Add `minimum`/`maximum` if sensible |
| `true` / `false` | `"boolean"` | |
| `'128.GB'` / `'24.h'` | `"string"` | Memory/time units are strings, not numbers |
| `[:]` / `[]` | `"object"` / `"array"` | |

Name and comment hints:
- `*_input`, `*_fasta`, `*_gtf`, `*_bed`, `*_bam` → `"format": "file-path"`; `*_outdir`, `*_dir` → `"format": "directory-path"`; `*email*` → `"format": "email"`
- `// enum: a, b, c` → `"enum": ["a", "b", "c"]`; `// DEPRECATED:` → `"deprecated": true` + `errorMessage`
- `input` with null default in a samplesheet pipeline → `"schema": "schema_input.json"`

## Parameter Grouping

| Group key | Title | fa_icon | Contents |
|-----------|-------|---------|----------|
| `input_output_options` | Input/output options | `fas fa-terminal` | input, outdir, email, multiqc_title |
| `reference_genome_options` | Reference genome options | `fas fa-dna` | genome, fasta, gtf, gff, index paths, igenomes_* |
| `institutional_config_options` | Institutional config options | `fas fa-university` | custom_config_*, hostnames (all hidden) |
| `max_job_request_options` | Max job request options | `fab fa-acquisitions-incorporated` | max_cpus, max_memory, max_time (all hidden) |
| `generic_options` | Generic options | `fas fa-file-import` | validate_params, monochrome_logs, etc. (most hidden) |

Add pipeline-specific groups (trimming, alignment, quality control options, ...). Rules:

1. Every param belongs to a `$defs` group, and every group has an `allOf` `$ref` entry.
2. Group keys are `snake_case`; titles end with "options" (e.g. `Input/output options`).
3. Internal/developer params go in a separate group with `hidden: true`; AWS/cloud-specific params in their own group.
4. List required params in the group's `required` array, not per param. `input` and `outdir` are almost always required.

Common `fa_icon` values: input files `fas fa-file-csv`/`fas fa-file`; output dirs `fas fa-folder-open`; genome `fas fa-dna`; toggles `fas fa-toggle-on`; numbers `fas fa-calculator`; email `fas fa-envelope`; settings `fas fa-cog`; cloud `fas fa-cloud-download-alt`; hidden `fas fa-eye-slash`; tools `fas fa-tools`.

## Validation Keys

```json
{ "type": "string", "pattern": "^\\S+\\.csv$" }
{ "type": "string", "enum": ["star_salmon", "star_rsem", "hisat2"] }
{ "type": "string", "format": "file-path", "exists": true }
{ "type": "integer", "minimum": 1, "maximum": 128 }
{ "type": "string", "deprecated": true, "errorMessage": "Use --email instead" }
{ "type": "string", "hidden": true }
```

## Sample Sheet Schema

For `schema_input.json` read [sample-sheet-specification.md](references/sample-sheet-specification.md): top-level `type: "array"` of objects, property order defines channel order, `meta` maps fields into the meta map, and unknown columns produce warnings.

## Generation Guidelines

1. Always use `"$schema": "https://json-schema.org/draft/2020-12/schema"` and `$defs`, not `definitions`.
2. Schema `default` must match `nextflow.config`; omit `default` when the value is null (never `"default": null` or `""`).
3. Add `fa_icon` to every param and group.
4. Hide institutional config, internal params and `igenomes_base`.

## Migration

When upgrading nf-validation or draft-07 schemas, read [schema migration](references/nf-schema-migration/README.md) before editing. Preserve validation, samplesheet tuple shape, help behavior and representative execution; schema syntax validation alone does not prove equivalence.
