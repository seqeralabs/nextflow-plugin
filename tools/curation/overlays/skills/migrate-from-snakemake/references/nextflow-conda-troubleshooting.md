<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
<!-- Purpose: Conda/container resolution failures during Snakemake→Nextflow migration. -->

# nextflow-conda-troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `PackagesNotFoundError` | Version not built for the platform (often `osx-arm64`), typo, or package moved channel | Bump to the latest stable available version, or use a container |
| `ResolvePackageNotFound` | Package doesn't exist in the channel | Check channel and package name |
| `UnsatisfiableError` | Version conflict between packages | Split into separate conda envs per process |
| `CondaEnvException` | Corrupt or stale env cache | Identify and clear the affected environment cache with the user's authorization, then rerun |

Diagnose with `conda search -c bioconda <package>` (or `<package>=<ver>`; `| tail -5` shows the newest builds).

Bioconda lags on ARM64. If a version is missing: try the latest available, use a container (x86 images run under emulation), or use Wave (`-with-wave`) to build a container from the conda spec.

## Conda directive format

```nextflow
process FOO {
    conda 'bioconda::bwa=0.7.19 bioconda::samtools=1.21'
    // or: conda params.tool_environment  (user-selected environment spec)
}
```

Unlike Snakemake: no `name:` field (Nextflow hashes env contents), multiple space-separated packages in one string, channel prefix required (`bioconda::`, `conda-forge::`).

## Container fallback

```nextflow
process FOO {
    container 'biocontainers/bwa:0.7.19--h577a1c6_0'
    // multi-tool: a BioContainers mulled-v2-<hash> image
}

profiles {
    conda  { conda.enabled  = true }
    docker { docker.enabled = true }
}
```
