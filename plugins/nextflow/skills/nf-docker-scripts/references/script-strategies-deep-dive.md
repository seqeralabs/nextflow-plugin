<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Script Strategy Deep Dive

## Shared helper commands

- **Any language:** the shebang picks the interpreter; the container must include it. Multi-language pipelines can use a combined conda environment or multi-tool Wave container.
- **Testing:** helpers are standalone executables. Test them with representative user-provided inputs, plus unit tests, type checks and shell lint using the tools in the user's environment — a major advantage over inline scripts and templates.
- **With nf-core modules:** verify how the project makes shared commands available to tasks. Module-owned commands work only with supported module packaging; Wave module binaries also need `nextflow.enable.moduleBinaries = true` and Wave. Without Wave, use a project-supported command or a template.

## `template` directive

Templates can read complex objects such as the meta map:

```python
sample_id = "${meta.id}"
is_paired = ${meta.single_end ? 'False' : 'True'}
reads = "${reads}".split()
```

Escaping — Nextflow interpolates before the script runs:

- `${variable}` — resolved by Nextflow
- `\${variable}` — passed literally to the script language
- `$variable` (no braces) — resolved only in Bash templates; literal in Python/R

For Python, use plain f-string `{var}` (no dollar sign) for Python variables, and escape shell variables with `\$`:

```python
import os
name = "${meta.id}"                           # resolved by Nextflow
result = f"Sample: {name}"                    # pure Python
home_dir = os.environ.get("HOME", "\${HOME}")  # \$ prevents interpolation
```

| Factor | Template | Shared helper |
|---|---|---|
| Default use | Process-specific multi-line scripts | Reusable standalone CLIs |
| Nextflow variables | Direct `${var}` | Passed as CLI arguments |
| Reuse | One template per process | One script, many processes |
| Testing | Harder (needs substitution) | Easy |
| Languages | One per template | Each script independent |

Module-owned helpers are not the default alternative to either: they are Wave-only.

## Wave module binaries (explicit request or existing use only)

With `nextflow.enable.moduleBinaries = true` and Wave active, Nextflow discovers module-owned helpers through the module packaging convention and Wave adds them to the container on a known `$PATH` location, so they behave like installed tools. If a module-owned and a shared pipeline helper share a name, the module-owned one wins for that module's processes.

Without Wave, move the scripts to shared pipeline helpers, inline them in `script:`, or (preferred for process-specific multi-line scripts) use `template`.

## Custom Dockerfiles

- **Minimal:** a compatible Micromamba base, packages from the user's environment spec, build caches cleaned, tasks run as the supported nonroot user.
- **Multi-stage:** build dependencies in one stage and copy only runtime artifacts into the final image; verify command discovery and interpreters there.

In the image: language runtimes, package dependencies (pip, conda, CRAN), compiled tools (samtools, bwa, GATK), system libraries. Not in the image: custom analysis, wrapper, transformation or reporting scripts — anything that changes with pipeline logic.

Nextflow's task cache keys on inputs plus the container. Rebuilding an image to update a script invalidates every cached result even when the tool is unchanged; keeping scripts out of the image keeps the cache valid across script-only changes.
