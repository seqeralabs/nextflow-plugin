<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Finding External References in Source Material

Inventory every input, output, configuration, helper, reference bundle and
temporary-storage dependency in the user's source, with its literal reference,
filename and line (or notebook cell), and role. Do not prescribe where items must live.

A literal-string search is incomplete: also follow assembled names and
locations, environment-variable roots, cloud references and URLs, and resolve
configuration values before calling the inventory complete.

## Language-specific signals

- **Python:** `open`, `Path`, `os.path.join`, `os.chdir`, dataframe readers/writers, environment lookups, import-path changes, globs, subprocesses. Distinguish a fixed root from a variable component.
- **R:** `setwd`, `getwd`, table readers/writers, RDS operations, `file.path`, `source`, `library`, `require`, environment lookups, `normalizePath`. A `setwd` affects every later relative reference.
- **Shell and Makefiles:** directory changes, sourced scripts, environment assignments and exports, module loads (often giving tool names and exact versions).
- **Snakemake:** config keys, included config, helper scripts, wrappers, conda specs, containers, shell blocks, input/output declarations. Missing config or helper code is a dependency gap.
- **Nextflow:** `params`, `publishDir`, `storeDir`, `workDir`, containers, `includeConfig`, project/launch/base-directory expressions.
- **WDL and CWL:** file declarations, command sections, containers, input locations.
- **Notebooks:** code cells, not stale output; report cell indices; extract only to user-approved locations.
- **Configuration and lockfiles** the source actually loads; missing config can hide the underlying references.

## Classify each reference

| Role | Typical conversion treatment |
|---|---|
| Sample or input data | Sample-sheet field or explicit pipeline input |
| Reference or index bundle | User-selected pipeline parameter or data link |
| Output destination | User-selected output parameter and publishing behavior |
| Configuration | Parameter defaults or execution profile |
| Helper code | Reproducibly available executable or module dependency |
| Scratch/temporary storage, logs | Runtime-managed; explain the treatment rather than guessing replacement locations |
