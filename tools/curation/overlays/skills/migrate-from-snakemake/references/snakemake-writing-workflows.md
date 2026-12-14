<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
<!-- Purpose: Migration-focused notes from official Snakemake writing/workflow grammar docs. -->

# snakemake-writing-workflows

Inventory these top-level constructs before translating, so none are missed:

- `rule`, `include`, `module` / `use rule` → DSL2 modules and subworkflows
- `configfile`, `workdir`, global settings → `nextflow.config` + `params`
- execution blocks (`shell`, `script`, `run`, `notebook`) and directives (`threads`, `resources`, `conda`, `container`, `log`, `params`) → process script sections and directives

Parse top-level statements first, and confirm `min_version` before inferring behavior.

Sources: https://snakemake.readthedocs.io/en/stable/snakefiles/writing_snakefiles.html, https://github.com/snakemake/snakemake/blob/main/docs/snakefiles/writing_snakefiles.rst
