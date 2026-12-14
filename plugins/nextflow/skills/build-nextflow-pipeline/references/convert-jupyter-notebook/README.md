<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

# Convert Jupyter Notebook to Nextflow

Use when converting an `.ipynb` file or notebook-based analysis into a pipeline.

Identify meaningful executable tasks rather than making each cell a process. Make shared variables, cell-order dependencies, random state, working-directory changes and interactive assumptions explicit. Wrap a single coherent analysis when appropriate; split independent tasks only when their file/value contracts are clear.

## Plan

0. **Audit** with `audit-conversion-readiness`: unreachable hardcoded paths and imported helper modules that were not provided.
1. **Analyze** analysis steps, inputs, outputs and dependencies between cells.
2. **Group** cells into distinct pipeline steps.
3. **Identify** container/environment requirements per step.

## Execute

For each step: extract its cells into a standalone script, wrap it in a process, connect processes with input/output channels, and set the `container` directive.

| Notebook content | Nextflow |
|---|---|
| Data loading cells | First process, with file inputs |
| Preprocessing / analysis / modeling cells | Intermediate compute processes |
| Visualization / output cells | Final processes, published outputs |
| Top-level imports | Each process that needs them |
| Shared variables | Values or files passed through channels |

## Verify

1. Compile the pipeline with the installed runtime; fix syntax errors and re-run.
2. Run `nextflow lint`.
3. Run representative input through the extracted source and the pipeline; compare expected scientific outputs and report any unresolved notebook state.

If Nextflow or execution tools are unavailable, report validation as unverified and read `install-nextflow`.
