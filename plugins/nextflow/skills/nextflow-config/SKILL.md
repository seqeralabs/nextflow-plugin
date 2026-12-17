---
name: nextflow-config
description: >
  Generate and explain Nextflow configuration files. Use when user asks to create,
  modify, debug, or understand nextflow.config files. Covers all config scopes,
  process selectors, profiles, executor settings, and container runtimes.
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. Establish the
pipeline, input data and execution environment from their request or current
context. Use user-selected locations for files and results.

For Seqera operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference. Any `platform_*` examples
describe API operations. Discover their exact names and parameter schemas with
`search_seqera_api`, then invoke `call_seqera_api` using those schemas. The host
manages OAuth for the connected MCP server.

# Nextflow Config Skill

Generate, explain, and troubleshoot `nextflow.config` files: executors, container
runtimes, process resources, profiles, retry strategies, Nextflow Platform (tower)
integration, and config precedence problems.

## References

- [config-guide.md](references/config-guide.md) — syntax, includes, params, process
  selectors and their priority, profiles
- [config-options.md](references/config-options.md) — index of every scope and option
  name, with notes on commonly misused options; links to the official reference

Do not invent option names; check them in `config-options.md`.

## Precedence (lowest to highest)

1. User-level Nextflow configuration
2. `nextflow.config` in the project dir
3. `nextflow.config` in the launch dir
4. `-c <file>`
5. `-profile` selections
6. `--param=value` on the command line

## Generation guidelines

1. Ask about the execution environment (local, HPC: slurm/sge/pbs, cloud:
   aws/gcp/azure), container runtime (docker, singularity, apptainer, conda), typical
   resource needs, and whether Nextflow Platform monitoring is wanted.
2. Separate environments into profiles (test, dev, production).
3. Group processes by resource needs with labels, not per-process `withName`.
4. Scale resources with `task.attempt` for retries, capped by `resourceLimits`.
5. Prefer block syntax for anything non-trivial and comment non-obvious settings.
6. Follow nf-core conventions when the pipeline uses nf-core patterns.
7. Leave paths (outdir, workDir, cache dirs, test data) for the user to choose.

## Patterns

### HPC (SLURM) with profiles

```groovy
params {
    input  = null
    outdir = null  // user supplies an output destination
}

process {
    cpus   = 2
    memory = 4.GB
    time   = 1.h

    withLabel: big_mem {
        cpus   = 16
        memory = 64.GB
        queue  = 'highmem'
    }
    withLabel: gpu {
        queue          = 'gpu'
        clusterOptions = '--gres=gpu:1'
    }
}

profiles {
    standard {
        process.executor = 'local'
        docker.enabled   = true
    }
    slurm {
        process.executor    = 'slurm'
        process.queue       = 'normal'
        singularity.enabled = true
    }
    test {
        params.input   = null  // user selects representative test data
        process.cpus   = 1
        process.memory = 2.GB
    }
}
```

### AWS Batch

```groovy
process {
    executor = 'awsbatch'
    queue    = 'my-batch-queue'
}
aws.region = 'us-east-1'
// Set aws.batch.cliPath only if the AMI's AWS CLI is not found automatically.
// Set workDir to the S3 work location selected for the user's environment.
```

### Nextflow Platform (tower)

```groovy
tower {
    enabled     = true
    endpoint    = 'https://api.cloud.seqera.io'
    accessToken = secrets.TOWER_ACCESS_TOKEN  // or export TOWER_ACCESS_TOKEN
}
```

Never write a literal token into a config file.

### Container runtimes

```groovy
docker {
    enabled    = true
    runOptions = '-u $(id -u):$(id -g)'
}
singularity {            // apptainer takes the same options
    enabled    = true
    autoMounts = true
    // Set cacheDir only when a user-selected shared, writable cache is required.
}
wave {
    enabled  = true
    strategy = ['conda', 'container', 'dockerfile', 'spack']
}
```

### Retry strategy and `errorStrategy` placement

Keep `errorStrategy` in config, not in module files. Per-module directives can be
overridden with `withName`, but spreading retry policy across modules makes
per-site tuning hard. Use one global policy:

```groovy
process {
    errorStrategy = { task.exitStatus in ((130..145) + 104) ? 'retry' : 'terminate' }
    maxRetries    = 1
    memory        = { 8.GB * task.attempt }
    time          = { 4.h * task.attempt }
}
```

130 (SIGINT), 137 (SIGKILL / OOM), 143 (SIGTERM) and 104 (ECONNRESET / preempted
spot instance) are signal-derived. Many tools exit `1` for every failure, so retrying
only signal codes avoids masking deterministic failures. Add a module-level
`errorStrategy` only for a well-understood, different failure mode (e.g. a download
step that should `ignore` 404s), and document why.

### `resourceLimits`

`resourceLimits` (24.04+) caps requests; a retry asking for more runs at the limit
instead of failing to schedule (without it, `8.GB * task.attempt` on attempt 9 asks
for 72 GB). Set it to the largest node or instance type, in config only, and vary it
per profile:

```groovy
process.resourceLimits = [cpus: 72, memory: 512.GB, time: 168.h]

profiles {
    local { process.resourceLimits = [cpus: 8, memory: 16.GB, time: 24.h] }
}
```
