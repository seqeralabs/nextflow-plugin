<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Recurring Failures, Customized Pipelines, and Fix Handoff

Read when the user presents several failed runs of one pipeline, asks which
failures recur, or wants a code fix (issue, branch, or pull request).

## 1. Decide whether a code change is warranted

| Class | Typical evidence | Code change? |
|---|---|---|
| **Pipeline defect** | same process + first error line across runs and inputs; parse/logic error; wrong channel shape; bad tool options | yes |
| **Environment / config** | IAM or credential denial, missing container, compute-env limits, wrong profile, quota | no — say which config or infrastructure to fix |
| **Transient remote-data access** | HTTP 5xx / 429, `Connection reset`, `SocketTimeout`, S3 `SlowDown`, FTP/SRA fetch timeouts; succeeded on retry/resume with same inputs | no — retry/resume; if it recurs, at most suggest `errorStrategy`/`maxRetries` on that fetch step |
| **Input-specific** | one sample fails with a tool error about that file | usually no — fix the input; change code only if the pipeline should validate or handle it |

A code change for a transient or environment failure is a false positive; say
"no code change needed" when that is the answer.

## 2. Recurrence

Fingerprint each failure (see [fingerprints-and-cascades.md](fingerprints-and-cascades.md)),
group runs by fingerprint, and rank:

1. seen in several runs with different inputs (likely defect)
2. seen repeatedly with the same inputs (defect or input)
3. one-off (likely transient; confirm with a later success)

Use only runs the user pointed at or the workspace lists for this pipeline, and
state how many runs the ranking uses.

## 3. Respect the customization

When the pipeline is a fork that diverged from nf-core (or another upstream):

- Before editing, read the failing module's Git history, tags, and CHANGELOG to
  learn *why* it differs (performance, a vendor tool wrapper, splitting a long
  task into distributed chunks).
- Don't revert to the upstream module. Removing the customization (e.g.
  collapsing distributed processing into one long task) is a regression even
  if the error goes away.
- Fix the root cause: no `errorStrategy 'ignore'`, no swallowed exceptions, no
  special-casing one sample ID, unless the user asks for a labelled workaround.
- If the fix belongs in a shared nf-core module, propose that upstream change
  separately.

## 4. Hand off for human review

The deliverable is a reviewable change, never a merge:

1. Create a branch using the user's naming convention.
2. Make the smallest root-cause fix. When test data allows, add or update an
   nf-test with the failing input pattern that fails before and passes after.
3. Run lint and the relevant tests; report the result.
4. Open a pull request (or an issue, if a ticket was asked for or no fix is
   warranted) with: failing run IDs/URLs, fingerprint, class, evidence excerpt,
   root cause, why the customization is preserved, the change, and how it was tested.
5. Do not merge, approve, or push to the default branch.

If no issue/PR tool is available, put the ticket body and patch in the response.
