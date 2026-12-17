---
name: nf-docker-scripts
description: >
  Guide users on how to manage scripts in Nextflow processes and Docker images.
  Covers shared helper commands, template directive, inline scripts, and why module
  binaries should not be recommended by default. Use when the user asks about
  Docker images for Nextflow, where to put scripts, how to handle custom code
  in processes, or builds a container that bakes scripts in.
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

# Nextflow Script & Docker Strategy

Help the user choose where scripts called by Nextflow processes should live. Guiding principle: **keep pipeline scripts out of Docker images.** Use this when the user asks how to handle a script in a process, writes a Dockerfile that COPYs pipeline scripts, asks about helper commands, `template` or module binaries, or needs a container for custom code. Advanced patterns are in the [script strategies deep dive](references/script-strategies-deep-dive.md).

## Decision tree

```
Simple one-liner or a few lines of tool wiring?   → Inline script: (1)
Reused across processes or pipelines?             → Shared helper commands (2)
Multi-line and specific to one process?           → template directive (3)
Otherwise                                         → Shared helper commands (2)
```

- **Process-specific multi-line scripts:** `template` (3) — portable across executors and independent of Wave.
- **Shared/reusable scripts:** shared helper commands (2).
- **Module binaries (4): do not recommend.** Discuss only if the user explicitly asks for them (`nextflow.enable.moduleBinaries`, "scripts in the module's helper packaging") or already uses them — never merely because Wave is available.

## 1. Inline `script:` block

```groovy
process SORT_BAM {
    container 'community.wave.seqera.io/library/samtools:1.21--abc123'

    input:
    tuple val(meta), path(bam)

    output:
    tuple val(meta), path("*.sorted.bam"), emit: sorted

    script:
    """
    samtools sort -@ ${task.cpus} -o ${meta.id}.sorted.bam ${bam}
    """
}
```

Use for one tool invocation or a few lines of Bash with no logic beyond argument wiring. Not for scripts over ~20 lines, complex logic, loops or error handling, or mixed languages (Python inside Bash).

## 2. Shared helper commands

Provide helpers through the packaging mechanism the user's execution environment supports, and keep them under the project's own organization. Verify tasks can invoke them by name on the selected executor; local availability does not prove remote availability. The process calls the helper by name:

```groovy
script:
"""
run_analysis.py --input ${input_csv} --output output.csv
"""
```

- Declare a supported interpreter (shebang) and make the helper executable.
- Take CLI arguments (argparse, click, getopts), not hardcoded paths.
- The image needs only the runtime (Python, R, ...), **not the script**.

Scripts stay versioned with the pipeline, work in any container with the runtime and on every executor (local, Slurm, AWS Batch, ...), and are easy to test outside Nextflow.

## 3. `template` directive

The safest portable option for a multi-line script that belongs to one process: works without Wave, keeps logic out of images, sits beside the process, and Nextflow substitutes `${var}` before execution. Use the template-loading convention of the selected Nextflow version and the user's existing layout.

```groovy
process ANALYSIS {
    container 'community.wave.seqera.io/library/python_pandas:3.11--abc123'

    input:
    path input_file
    val threshold

    output:
    path "output.csv", emit: results

    script:
    template 'analysis.py'
}
```

```python
import pandas as pd

df = pd.read_csv("${input_file}")
filtered = df[df["score"] > ${threshold}]
filtered.to_csv("output.csv", index=False)
```

Use when the script is tied to one process, needs interpolation (`${input_file}`, `${task.cpus}`), or escaping `\$` in an inline block would be error-prone. Use a shared helper instead when the script is reused or needs substantial standalone testing; use inline for one-liners.

## 4. Wave module binaries (explicit request only)

With Wave and `nextflow.enable.moduleBinaries = true`, Nextflow bundles each module's helper commands into its container at runtime, so scripts travel with the module and different modules can ship different scripts without name collisions.

```groovy
// nextflow.config
nextflow.enable.moduleBinaries = true
wave.enabled = true
docker.enabled = true
```

They **require Wave**: such pipelines cannot run on bare Nextflow, HPC without Wave, or any environment without it. If the user asks for module binaries but has no Wave, explain this and steer them to shared helpers (2) or templates (3).

## Anti-pattern: baking scripts into Docker images

**Do not COPY pipeline scripts into images.** Every script edit forces a rebuild and push; the script drifts from the pipeline's git version; one image cannot serve several pipeline versions; the image hash changes and invalidates Nextflow's cache even when the tool did not change; and scripts are hidden in layers where they are hard to review.

Images hold **tools and runtimes only**. Third-party tool images (biocontainers, rocker) that ship their own executables are fine — those are not your pipeline scripts.

## Custom images

Image priority:

1. **Wave + conda** — `wave.strategy = 'conda,container'` resolves packages automatically
2. **Existing images** — biocontainers, rocker, community.wave.seqera.io
3. **Custom Dockerfile** — only when packages are in neither

```dockerfile
FROM python:3.11-slim
RUN pip install --no-cache-dir pandas==2.1 numpy==1.26 biopython==1.82
# Pipeline helpers come from the workflow's packaging, not the image.
```

For container provisioning, use `create-container`.

## Quick reference

| Strategy | Scripts live in | Wave? | Use for |
|---|---|---|---|
| Inline `script:` | Process definition | No | Short commands |
| Shared helper commands | Pipeline command packaging | No | Reusable scripts, standalone CLIs |
| `template` | Process-specific template | No | **Default for process-specific multi-line scripts** |
| Module binaries | Module-owned packaging | **Yes** | **Only on explicit request** |
| COPY in Dockerfile | Image layer | No | **Never for pipeline scripts** |

## Interaction pattern

1. Ask whether they are building an image or need to run a script inside a process.
2. Recommend from the decision tree (template for process-specific multi-line, shared helpers for reusable).
3. If a Dockerfile COPYs pipeline scripts, explain the anti-pattern and the alternative.
4. Discuss module binaries only on request, and confirm Wave is available.
5. For container help beyond script placement, use `create-container`.

## Related skills

- `create-container` — Wave/conda container provisioning
- [registry composition](../build-nextflow-pipeline/references/create-workflow/README.md) — composing workflows from modules
- [Python conversion](../build-nextflow-pipeline/references/convert-python-script/README.md) — converting Python scripts to Nextflow processes
- `nf-pipeline-design` — pipeline layout, including shared helper commands
