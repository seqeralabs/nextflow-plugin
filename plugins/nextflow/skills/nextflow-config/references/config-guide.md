<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Configuration guide

Full docs: <https://www.nextflow.io/docs/latest/config.html>.

## Files and precedence

Nextflow merges config files in this order (later wins):

1. User-level config of the selected Nextflow installation
2. `nextflow.config` in the project directory
3. `nextflow.config` in the launch directory
4. Files given with `-c <files>`

`-C <file>` uses only the given file(s) and ignores all others.

## Syntax

A config file holds assignments, blocks, includes and comments. Options are set
declaratively, but values can be any expression. Dot and block syntax are
equivalent at any depth:

```groovy
executor.retry.maxAttempt = 5
executor { retry.maxAttempt = 5 }
executor { retry { maxAttempt = 5 } }
```

`includeConfig 'conf/base.config'` includes another file; relative paths resolve
against the including file. Include only at the top level or inside a profile.

Globals: `launchDir`, `projectDir` (`baseDir` is a deprecated alias), `secrets`
(map of pipeline secrets), and `env('NAME')` (25.04+) to read a launch-environment
variable.

## Parameters

Define `params` in config only when other config options use them. Declare script
parameters in the script and override them in profiles:

```groovy
// nextflow.config
params.publish_mode = 'copy'
workflow.output.mode = params.publish_mode

profiles {
    test { params.input = null }  // user supplies representative test input
}
```

An included config sees only params defined before the `includeConfig` line.

## Process configuration

The `process` scope sets process directives outside the pipeline code.

- `withLabel: big_mem { ... }` targets processes with that label.
- `withName: hello { ... }` targets a process by name or by its include alias; alias
  selectors beat original-name selectors.
- Selectors accept regex (`withLabel: 'hello|bye'`, `withName: 'ALIGN_.*'`) and
  negation (`withLabel: '!hello'`, `withName: '!align.*'`).
- Quote names only if they contain special characters (`-`, `!`, `|`, `:`, ...) or
  are keywords.

Priority (lowest to highest):

1. `process` settings without a selector
2. Directives in the process definition
3. `withLabel` matching any process label
4. `withName` matching the process name
5. `withName` matching the include alias
6. `withName` matching the fully qualified name (`'aloha:bye'`)

```groovy
process {
    cpus = 4                           // all processes
    withLabel: hello { cpus = 8 }      // label hello
    withName: bye { cpus = 16 }        // process named or imported as bye
    withName: 'aloha:bye' { cpus = 32 } // bye called from workflow aloha
}
```

## Profiles

`profiles { name { ... } }` defines settings selected with `-profile a,b`. Without
`-profile`, the `standard` profile is used if defined. Profiles apply in the order
they are **defined in the config**, regardless of command-line order; with strict
syntax (25.04+) they apply in command-line order.

## Workflow handlers

`workflow.onComplete = { ... }` and `workflow.onError = { ... }` in config are
deprecated since 25.10; use a trace observer in a plugin instead.
