<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. Establish the
pipeline, input data and execution environment from their request or current
context. Use user-selected locations for files and results. Consult companion
skills, bundled references and optional helpers by name when available.

For Seqera operations, read the [MCP connection](../../../launch-workflow/references/seqera-mcp/README.md) connection reference. Any `platform_*` examples
describe API operations. Discover their exact names and parameter schemas with
`search_seqera_api`, then invoke `call_seqera_api` using those schemas. The host
manages OAuth for the connected MCP server.


# Repair Failing nf-tests

Fix nf-test failures using evidence, not guesswork: every hypothesis and edit must trace back to concrete test output. Use this for failing tests, snapshot mismatches and assertion errors. For new tests use `nf-test`; for pipeline bugs unrelated to tests use `repair-workflow`.

Do not change Nextflow version, profiles, executor config, `maxForks`, GPU profiles, resource directives or container/tool versions speculatively, rewrite pipeline logic when only expectations changed, update snapshots blindly, or edit files the failure does not point to.

nf-test always runs fresh in its own managed work directory without `-resume`, so the Nextflow resume cache never causes an nf-test result. Treat every failure as real.

## Repair Protocol

### 1. Examine the evidence

From the full nf-test output, extract:

1. **Which test failed** — file, test name, assertion line.
2. **Failure type** — snapshot mismatch (what changed in the diff), assertion error (expected vs actual), process failure (exit code, stderr), or infrastructure (missing files, container, timeout).
3. **What exactly differs** — e.g. process count 5 → 6, an MD5 changed, an output file name changed.

If output is insufficient, **stop and ask** for the full `nf-test test --verbose` output, the `.nf.test.snap` diff, or `.command.log` / `.command.err` of the failed task. Do not proceed without evidence.

### 2. Classify into exactly one category

**A. Expected change — update the test.** The pipeline changed intentionally: a process was added (count increases), a tool bump changed checksums, an output channel was renamed/restructured (keys change), a new output was added. Check the change against independent expected behavior, select only the affected test with the project's selector, run with `--update-snapshot`, then review the new snapshot. Never update the whole suite indiscriminately.

**B. Regression — fix the code, not the test.** A process that should run is missing from the trace, outputs are empty or malformed, a non-zero exit with a meaningful `.command.err`, or broken channel wiring.

**C. Non-deterministic output — stabilize the test.** Timestamps, dates, UUIDs, file ordering or floating-point precision vary between runs. Filter unstable values or use targeted assertions:

```groovy
// instead of snapshot(process.out).match()
assert snapshot(process.out.versions).match("versions")
assert snapshot(
    process.out.report.collect { path(it[1]).readLines().findAll { !it.contains("timestamp") } }
).match("report")
```

**D. Environment/infrastructure — fix the setup.** Missing test data ("No such file"), container pull failures, unknown profile, out of memory or timeout. Fix configuration, not pipeline code or assertions.

### 3. Plan precise changes

Before editing, write down: the file(s), the specific edit, why it addresses the step 1 evidence, and the expected test result. If you cannot state all four, gather more evidence. Each change addresses exactly one cause; do not bundle fixes.

### 4. Apply one change at a time

Make the smallest edit for the identified cause, without unrelated refactors, and test immediately.

### 5. Run the tests

Run only the failing test(s) with `nf-test test --verbose` first, then the full suite to check for regressions. Compare against the step 1 baseline.

### 6. Evaluate

| Outcome | Evidence | Action |
|---------|----------|--------|
| **Fixed** | Target test passes, no new failures | Run full suite, then done |
| **Improved** | Failure materially changed in kind (not just a new line number or reworded error) | Back to step 1 with the new output |
| **Regressed** | New failures, or original failure unchanged | Revert, back to step 1 |

If more failures remain, loop from step 1. If the next step is ambiguous, stop and ask the user.

## Snapshot diffs

`.nf.test.snap` is JSON. Interpret changes:

- **Process count changed** → process added/removed; check if intentional. An unexpected decrease means fix the code.
- **MD5 changed** → content differs; tool version change or non-determinism. If you cannot trace it to an intentional change, fix the code.
- **Channel structure changed** → check workflow `emit:` blocks and tuple shapes.
- **New keys** → new outputs; check if intentional. **Keys disappeared** → likely a regression.

Update a snapshot only when the change was intentional, the new values are correct (not just different), and you can explain each changed value. Missing or malformed output means fix the code.

## Escalation

If the failure persists after two cycles, your hypothesis is wrong; do not retry the same approach. Re-read the full output from scratch, inspect the affected task's actual outputs and `.command.sh` (locations as reported by nf-test, not assumed), read the `.nf.test.snap` file directly, write a one-paragraph hypothesis, and only then edit again or ask the user for help.

## Related Skills

- `nf-test` for writing tests, assertions and plugin APIs
- `repair-workflow` for pipeline logic unrelated to test assertions
- `nf-pipeline-design` for structural design rules
