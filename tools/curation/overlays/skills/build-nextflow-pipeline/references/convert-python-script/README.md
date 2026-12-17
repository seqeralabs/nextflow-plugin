<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

# Convert Python Script to Nextflow

Convert standalone Python scripts into idiomatic Nextflow DSL2 processes and workflows. For full Snakemake workflows, use `migrate-from-snakemake` instead.

## Workflow

0. **Audit readiness** with `audit-conversion-readiness` for anything beyond a self-contained script: unreachable hardcoded paths, and imports or helper scripts never provided.
1. **Analyze** inputs, outputs, dependencies and logic.
2. **Choose** wrap vs. rewrite (below).
3. **Generate processes**, one per logical unit, and **wire** them with channels.
4. **Publish** final outputs to the user-selected destination.
5. **Capture** Python dependencies in a conda env or container.
6. **Write** nf-test stubs for each process.

## Strategy 1: Wrap (preferred)

Keep the script intact when it is complex, well-tested, library-heavy (pandas, numpy, scikit-learn) or maintained externally.

```groovy
process PYTHON_ANALYSIS {
    conda "python=3.11 pandas=2.1"
    container "biocontainers/python:3.11"

    input:
    path input_file
    path analysis_script

    output:
    path "output.csv", emit: results

    script:
    """
    python "${analysis_script}" \\
        --input "${input_file}" \\
        --output output.csv
    """
}
```

- Stage the user's script as an input or use a verified executable in the selected environment; do not assume a helper location.
- Derive arguments and output names from the script's actual interface; refactor hardcoded paths into `argparse`/`click` arguments.
- Pin dependencies in `environment.yml` or `requirements.txt`.

## Strategy 2: Rewrite

For short (<50 lines of logic) file manipulation, parsing or reformatting without heavy libraries, use operators or a small inline script:

```groovy
process PARSE_RESULTS {
    input:
    path csv_file

    output:
    path "filtered.csv", emit: filtered

    script:
    """
    python - <<'PYTHON'
    import csv
    with open("${csv_file}") as f:
        rows = [r for r in csv.DictReader(f) if float(r["score"]) > 0.5]
    with open("filtered.csv", "w") as f:
        w = csv.DictWriter(f, fieldnames=rows[0].keys())
        w.writeheader()
        w.writerows(rows)
    PYTHON
    """
}
```

`script:` blocks run in a shell, so invoke the interpreter explicitly. Nextflow interpolates `${var}` first: escape shell/Python `$` as `\$` (`\${PYTHONPATH}`, `\$(which python)`).

## Mapping Python to Nextflow

| Python | Nextflow |
|---|---|
| `open("in.txt")`, `pd.read_csv()`, `sys.argv[1]`, argparse positional | `path` / `val` / `tuple` inputs |
| argparse flags | `params` (in `nextflow.config`) passed as `val` inputs or `ext.args` |
| `glob.glob("*.fastq")`, listing inputs | `Channel.fromPath(params.input)` |
| `open("out.csv", "w")`, `plt.savefig()` | Declared `path` outputs |
| Return value / print | `env` or `stdout` output |
| `shutil.copy` / `os.rename` to an output dir | Published workflow outputs |
| `for f in files:`, sequential loop | Channel elements; chained processes parallelize automatically |
| `if condition:` | `.branch { }` / `.filter { }` |
| `zip(a, b)` / `dict[key]` | `.join()` / `.combine()`; `[meta, file]` tuples |
| `try/except` | `errorStrategy 'retry'` or `'ignore'` |
| `multiprocessing` | Preserve within-task parallelism via `task.cpus`; Nextflow schedules independent instances |

Sequential Python (`data = load(); cleaned = clean(data); ...`) becomes chained calls:

```groovy
workflow {
    input_ch = Channel.fromPath(params.input, checkIfExists: true)
    LOAD_DATA(input_ch)
    CLEAN(LOAD_DATA.out.data)
    ANALYZE(CLEAN.out.cleaned)
}
```

Required arguments become `params` with `null` defaults (`input = null`, `outdir = null`); optional ones keep their argparse defaults (`threshold = 0.5`).

## Dependencies and containers

Generate an `environment.yml` from imports (channels `conda-forge`, `bioconda`; pinned versions). Prefer Wave containers from `community.wave.seqera.io`, with the `oras://` form for Singularity; use BioContainers for standard tools; fall back to a custom Dockerfile only when necessary.

## Process rules and pitfalls

1. One logical task per process; declare every output as `path`, not shell redirects to undeclared files.
2. Use `task.cpus` and `task.memory`, not hardcoded resources.
3. No absolute or hardcoded paths; Nextflow stages inputs into isolated work dirs. Use inputs, `${projectDir}` or relative paths.
4. Don't manage temp files or install dependencies in the script block; use `conda`/`container` directives.
5. Scripts must be idempotent and exit non-zero on failure (`sys.exit(1)`).
6. Handle global state or database writes explicitly (`val` outputs or external storage).

## Checklist

- [ ] All Python inputs and outputs mapped to declared Nextflow inputs and outputs; user-facing outputs published
- [ ] Dependencies captured in `environment.yml` or a container; wrapped script available as an input or verified executable
- [ ] No hardcoded paths; `task.cpus`/`task.memory` used; configurable values in `params`
- [ ] Channels wire processes correctly; non-zero exit on failure preserved; `\$` escaped
- [ ] Representative execution matches the source's expected scientific outputs, with justified numerical tolerances
