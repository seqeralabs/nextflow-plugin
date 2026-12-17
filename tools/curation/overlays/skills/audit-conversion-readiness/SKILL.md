---
name: audit-conversion-readiness
description: >
  Read-only first-pass audit of source material (scripts, notebooks,
  Snakemake/WDL/CWL workflows, legacy in-house pipelines) before converting or
  migrating it to Nextflow. Inventories every hardcoded or external file path,
  probes which of them are actually reachable from this session, and flags tool
  code and dependencies that are referenced but were never provided. Run this
  before any conversion work, and whenever the user asks to "audit this before
  converting", "find the hardcoded paths", "can you actually access these files
  or reference data", "what's missing before we convert this", "what will block
  this port to Nextflow", or "why can't you read this path". Output is a
  blockers-first report plus one consolidated list of what the user needs to
  supply — no pipeline code.
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. Establish the
source material and execution environment from their request or context.

For Seqera operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference. `platform_*` examples
describe API operations: discover exact names and schemas with `search_seqera_api`,
then invoke `call_seqera_api`. The host manages OAuth for the connected MCP server.

# Audit conversion readiness

Conversions fail slowly when the source points at data or code that is not
available: a pipeline gets written against unreadable paths, or against a helper
script never in the handover. This is the cheap first pass, and it is read-only:
inventory, probe, report. Write no `.nf` files, scaffold nothing, and edit no
source material. Verdicts:

- **BLOCKED** — do not convert; the blockers would make the pipeline guesswork.
- **READY WITH GAPS** — conversion can start; named items must land before an end-to-end run.
- **READY** — nothing blocking; hand off to the conversion skill.

## Step 0 — establish what access you have

Every later reachability claim depends on this; name it in the report.

| Session type | Probe with | Can reach |
|---|---|---|
| Local execution (CLI) | Host shell and file-reading tools | The user's machine and its mounts |
| Cloud sandbox (web) | Sandbox shell/file tools, if available | Only the sandbox VM, cloned repos and downloads |
| Neither | — | Only what was pasted into the conversation |

Access to a remote environment does not imply access to the user's local files,
lab storage or cluster mounts. Cloud URIs (`s3://`, `gs://`, `az://`) may need
credentials; absent credentials are not absent data.

## Step 1 — inventory every external reference

Collect exhaustively before judging. Read [reference patterns](references/reference-patterns.md)
for per-language signals. For each hit record the literal reference, `file:line`
(or notebook cell) and its role (input data, reference/index bundle, output
location, config, helper code, scratch); the role decides its fate in the
pipeline, and provenance lets the user check your calls. Leave out irrelevant
generated task artifacts, dependency environments, vendored material and notebook
output cells.

## Step 2 — probe reachability

Use the Step 0 tools to check existence, readability and rough size or file count,
batching probes into one command per surface. Assign exactly one status:

| Status | Meaning |
|---|---|
| `reachable` | Probed and readable from here |
| `missing` | Probed here, and it does not exist |
| `unreachable-from-here` | Real for the user, structurally out of reach for this session |
| `needs-credentials` | Cloud URI with no working credentials in this session |
| `unknown` | Not probed — say why |

Never report a path as verified unless a probe returned; `unknown` is a useful answer.

For cloud URIs, check for an existing workspace data link before asking for keys
(the authenticated MCP connection handles credentials; do not curl Platform):

1. `search_seqera_api(query="list data links in the workspace")` — returns API names only.
2. `call_seqera_api(service="platform", api_name=<list-data-links name from step 1>, parameters={...})`
   with the workspace id from the user or an authenticated workspace lookup.
3. Match each `s3://` / `gs://` / `az://` URI against the returned links.

An existing data link usually answers "how will the pipeline read this". Load
`seqera-data-links` only to *create* one.

## Step 3 — audit tool and helper code

Every `import`, `source()`, `library()`, `script:`, wrapper, jar and bare shell
command is a dependency claim to resolve against what you were given. Read
[tool availability](references/tool-availability.md) for the procedure:
container/module availability, pinned versions, and the categories that block
outright (license-gated, registration-gated downloads, GPU-only, separate
reference bundles). Turn unpinned versions into explicit questions ("Which
`samtools` version was this validated against?") rather than guesses.

## Step 4 — report, blockers first

Follow [the report template](references/report-template.md): verdict and audited
surface; blockers, each with the one action that clears it; full inventory with
role, status and intended fate (parameter, samplesheet column, container, staged
input); and every question in one numbered list. Ask once — a drip-feed of
questions is the time sink this audit exists to prevent.

## Step 5 — hand off

- [Parameter triage](../nextflow-schema/references/triage-pipeline-parameters/README.md) — turn surviving paths and constants into a parameter surface and schema
- `create-container` or `nf-docker-scripts` — tools with no usable image
- `search-existing-modules` — tools that may already have a module
- `find-alternative-tools` — tools blocked by license, GPU requirements or abandonment
- `seqera-data-links` — cloud data the pipeline must read
- The conversion itself: [Python](../build-nextflow-pipeline/references/convert-python-script/README.md), [R](../build-nextflow-pipeline/references/convert-r-script/README.md), [notebook](../build-nextflow-pipeline/references/convert-jupyter-notebook/README.md), `migrate-from-snakemake`, or [registry composition](../build-nextflow-pipeline/references/create-workflow/README.md)

## Guardrails

- Report what you probed, not what you assume.
- Never substitute a plausible-looking reference file, genome build or container
  for one you could not find; a wrong genome yields a pipeline that runs and is
  silently incorrect.
- A missing file is a question for the user, never a reason to drop the step.
- Hardcoded paths are findings, not bugs to fix in place; they are resolved in
  the parameter surface during parameter triage.
