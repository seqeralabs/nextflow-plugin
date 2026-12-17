<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
<!-- Purpose: Migration-focused notes from official Snakemake rules documentation. -->

# snakemake-rules-core

Rule semantics to preserve during migration.

- **Rule anatomy:** `input`, `output`, `params`, `log`, `threads`, `resources`, `shell`/`script`/`run` map to process inputs/outputs and directives.
- **Wildcards:** output patterns drive DAG resolution; `wildcard_constraints` and ambiguous-rule behavior matter when rewriting path logic. Make tuple/meta channels explicit instead of inferring from filenames.
- **Aggregation and input helpers:** `expand`, `collect`, input functions, `lookup` and `branch` encode fan-in and dynamic dependencies. Map them to channel transforms (`map`, `flatMap`, `collect`, `combine`) and explicit wiring.
- **Compute:** `threads` and `resources` (including dynamic ones) map to `cpus`, `memory`, `time`, labels and executor config.
- **Execution form:** `script`, `wrapper`, `conda`, `container` indicate whether to reuse an existing module or write a local one.

Per rule, record wildcard patterns and constraints, thread/resource semantics, body type (shell/script/wrapper/run), and the `rule all` / default target behavior.

Sources: https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html, https://github.com/snakemake/snakemake/blob/main/docs/snakefiles/rules.rst
