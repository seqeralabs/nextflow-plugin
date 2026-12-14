<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
<!-- Purpose: Migration-focused notes from official Snakemake testing docs. -->

# snakemake-testing-unit-tests

`snakemake --generate-unit-tests` creates per-rule Pytest tests with expected outputs captured from a successful run; inspect the generated files where the tool writes them.

1. Run Snakemake on tiny, deterministic fixture data (`--notemp`) so tests stay fast and versionable.
2. Generate the unit tests and run pytest to validate the baseline.
3. Port their intent to `nf-test` as spec tests (expected behavior) and regression tests (bug reproductions), reusing output comparison patterns where exact byte parity is required.

Sources: https://snakemake.readthedocs.io/en/stable/snakefiles/testing.html, https://github.com/snakemake/snakemake/blob/main/docs/snakefiles/testing.rst
