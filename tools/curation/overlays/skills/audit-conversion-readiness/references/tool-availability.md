<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Auditing tool and helper-code availability

Per dependency, answer: **was the code provided?** and **can the tool be
containerized and run?** Conversion cannot start until both are answered for every step.

## 1. Resolve helper code against what you were given

| Source pattern | Resolves to |
|---|---|
| Python or R helper invocation | The referenced helper (and its dependencies) must be provided |
| `source("helpers.R")`, `import mylab.utils` | Sibling module or an internal package |
| Modified import search location | An external library that must be available |
| Snakemake `script:` / `wrapper:` | Helper script or a pinned wrapper repo revision |
| Java JAR, compiled or vendored helper | A binary or source artifact, not a Python/Conda package |
| Versioned cluster module load | Required tool and validated version |

Anything unresolved is a blocker. State exactly what you need: the file, the
internal package name and version, or permission to reimplement the logic from
its description. Watch for:

- **Internal/private packages** not on PyPI, CRAN, Bioconductor or conda — need
  source or a wheel, installed into the process container.
- **Vendored binaries without source** — record filename and architecture; a
  Linux container cannot run a macOS-only binary.

## 2. Check external tool availability

For each bare command (`bwa`, `samtools`, `salmon`, `gatk`, vendor CLIs), stop at the first answer:

1. **Existing module** (`search-existing-modules`) — container, versions and stub already solved.
2. **Bioconda / Biocontainers** — note the recipe name, often not the command name.
3. **Official upstream image** (Docker Hub, quay.io, `nvcr.io`) with a pinned tag, not `latest`.
4. **Build required** — hand off to `create-container`; don't assume a Dockerfile is trivial.

Name the image, or its absence, per tool: "needs build" is a schedule fact the user should see now.

## 3. Categories that block outright

Flag these even when a container exists — they change the plan:

- **License-gated** tools that cannot ship in a public image — ask how the license is provisioned.
- **Registration-gated downloads** (some annotation databases, model checkpoints) — become a staged input or data link.
- **GPU-only** — record the CUDA/driver expectation; with no GPU target, route to `find-alternative-tools`.
- **Interactive or GUI-only** — need a headless mode or removal from scope.
- **Abandoned with no image or source release** — treat as missing; offer alternatives.

## 4. Versions

Unpinned versions are a reproducibility gap. Gather evidence from `module load`
lines, lockfiles (`environment.yml`, `requirements.txt`, `renv.lock`,
`Pipfile.lock`), container tags, logged `--version` output and methods sections;
ask once about the rest. Surface separately: tools whose output format changed
across major versions (VCF callers, annotators), and runtime floors
(`python>=3.10`, R 4.3+) that constrain the base image.

## 5. Output

One row per dependency, blockers first:

| Dependency | Kind | Provided? | Version | Container / module | Status |
|---|---|---|---|---|---|
| `mylab.qc` | internal package | no | unknown | needs install into image | **blocker** — need source or wheel |
| `novoalign` | external tool | n/a | 4.03 | no public image | **blocker** — license |
| `samtools` | external tool | n/a | unpinned | nf-core module `samtools/sort` | ok — confirm version |
| `picard.jar` | vendored binary | yes | 2.27.5 | biocontainers image available | ok |
