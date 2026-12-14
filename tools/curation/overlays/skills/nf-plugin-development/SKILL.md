---
name: nf-plugin-development
description: >
  Create Nextflow plugins using the official nf-plugin-template and publish to the
  Nextflow plugin registry. Covers extension points (operators, functions, factories,
  executors, trace observers), project structure, testing, and publishing. Use when
  the user wants to create a new plugin or add custom functionality to Nextflow.
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session and user-selected
locations for files. For Seqera operations, read the
[MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference:
`platform_*` examples describe API operations; discover exact names and schemas
with `search_seqera_api`, then invoke `call_seqera_api`. The host manages OAuth.

# Nextflow Plugin Development

Use for creating plugins (functions, executors, trace observers), testing them
locally, and publishing to the Nextflow plugin registry.

## Environment Setup: Verify the JDK

Gradle needs a full JDK, not a JRE. In Docker/devcontainers with OpenJDK from
`apt`, the `release` file often omits `IMAGE_TYPE=JDK`, so toolchain resolution
fails with "No matching toolchain found" although `java -version` works. Check the
JDK's runtime metadata; if Gradle misclassifies it, repair or replace it with the
environment's package manager. Select a supported JDK with `JAVA_HOME` before
running the project's Gradle build.

## Create a Plugin

```bash
nextflow plugin create               # interactive
nextflow plugin create nf-my-plugin
```

This scaffolds a project from nf-plugin-template: Gradle build, Groovy/Java
sources, example extension points, GitHub Actions and tests. Locate components
from the user's files rather than assuming a layout.

## Extension Points

### Functions

```groovy
import nextflow.plugin.extension.Function
import nextflow.plugin.extension.PluginExtensionPoint

class MyPluginExtension extends PluginExtensionPoint {
    @Function
    String sayHello(String name) { return "Hello, ${name}!" }
}
```

```nextflow
include { sayHello } from 'plugin/nf-my-plugin'

workflow {
    println sayHello('World')
}
```

### Trace Observers

React to workflow lifecycle events. Use `TraceObserverV2` and
`TraceObserverFactoryV2`; the v1 interfaces are deprecated.

```groovy
import nextflow.trace.TraceObserverV2
import nextflow.trace.TraceObserverFactoryV2
import nextflow.script.WorkflowMetadata
import java.util.concurrent.ConcurrentHashMap
import java.util.concurrent.atomic.AtomicInteger

class MyPluginObserver implements TraceObserverV2 {
    // Thread-safe state: onProcess* callbacks run concurrently
    private final AtomicInteger totalTasks = new AtomicInteger(0)
    private final ConcurrentHashMap<String, Integer> countByProcess = new ConcurrentHashMap<>()

    @Override
    void onFlowCreate(Session session) {
        println "Workflow starting: ${session.runName}"
    }

    @Override
    void onProcessComplete(TaskHandler handler, TraceRecord trace) {
        totalTasks.incrementAndGet()
        countByProcess.merge(trace.process, 1, Integer::sum)
    }

    @Override
    void onFilePublish(Path destination, Path source) {
        println "Published: ${destination}"
    }

    @Override
    void onFlowComplete(WorkflowMetadata meta) {   // takes WorkflowMetadata, not no-arg
        println "Run ${meta.runName} success=${meta.success} tasks=${totalTasks.get()}"
    }
}

class MyPluginObserverFactory implements TraceObserverFactoryV2 {
    @Override
    Collection<TraceObserverV2> create(Session session) {
        return [new MyPluginObserver()]
    }
}
```

**Run-level metadata is on `meta`, not `session`** (the `session` forms fail
under `@CompileStatic`): `meta.launchDir`, `meta.scriptName` (not
`meta.mainScript`), `meta.runName`, `meta.revision`, `meta.commitId`,
`meta.success`, `meta.duration`.

**Thread safety:** `onProcessComplete`, `onProcessCached` and `onProcessSubmit`
run concurrently on task monitor threads. Mutable state there must be
thread-safe, or you get intermittent `ConcurrentModificationException`:
`AtomicInteger` for counters, `CopyOnWriteArrayList` for lists,
`ConcurrentHashMap` for maps, `CopyOnWriteArraySet` for sets. `onFlowCreate`
and `onFlowComplete` run on the main thread.

### Custom Executors

```groovy
import nextflow.executor.Executor
import nextflow.processor.TaskHandler
import org.pf4j.ExtensionPoint

class MyExecutor extends Executor implements ExtensionPoint {
    @Override
    String getName() { return 'my-executor' }

    @Override
    TaskHandler createTaskHandler(TaskRun task) {
        return new MyTaskHandler(task, this)
    }
}
```

Use it with the `executor 'my-executor'` process directive.

## Configuration Scope and Session Context

```groovy
class MyPluginConfig {
    String apiUrl = 'https://default.api.com'
    int timeout = 30
}

class MyPluginExtension extends PluginExtensionPoint {
    private Session session

    @Override
    void init(Session session) {
        this.session = session
        def config = session.config.navigate('myplugin') as Map ?: [:]
        this.settings = new MyPluginConfig(config)
    }

    @Function
    Path resolveFile(String path) { return session.baseDir.resolve(path) }
}
```

Users configure it in `nextflow.config`:

```groovy
myplugin {
    apiUrl = 'https://custom.api.com'
    timeout = 60
}
```

## Build and Test

Work in this order, so compile errors are not debugged as Nextflow runs:

1. Run the project's `compileGroovy` task (syntax and static-type errors).
2. Run its `test` task (Spock unit tests).
3. Run `assemble` and the local plugin installation task.
4. Run the user-selected validation pipeline with the matching plugin id/version.
5. Check that run's `.nextflow.log` for silent observer errors.

```groovy
class MyPluginExtensionTest extends Specification {
    def 'should say hello'() {
        expect:
        new MyPluginExtension().sayHello('World') == 'Hello, World!'
    }
}
```

To test without publishing, set `NXF_PLUGINS_TEST_REPOSITORY` to the repository
the user's build produces, then run the validation pipeline with that version.

## Publish to the Registry

1. The user gets an API token at https://registry.nextflow.io/.
2. Configure the `npr.apiKey` Gradle property through the user's credential
   mechanism; keep the token out of source files (`npr.apiKey=your-api-token-here`).
3. Check: `README.md` present (used as the registry description), correct version
   in `gradle.properties`, all tests pass.
4. When publishing is authorized, run the project's release or `publishPlugin` task.
   The plugin appears at [registry.nextflow.io](https://registry.nextflow.io).

Best practices: start with functions; use the `nf-` name prefix; include unit
tests and a validation pipeline; document usage in the README; use semver; give
clear errors for misconfiguration.

## Gotchas

**`session.containerConfig` is a typed object** (`DockerConfig`,
`SingularityConfig`, ...), not a `Map`. Map-style access throws
`IncompatibleClassChangeError` at runtime:

```groovy
// WRONG: session.containerConfig?.engine
def engine = 'none'
try { engine = session.containerConfig?.getEngine() ?: 'none' } catch (Throwable ignored) {}
```

**Use `@CompileStatic`** on Groovy classes to catch API errors at compile time,
and watch for:

```groovy
def avg = (records.collect { it.duration }.sum() as double) / records.size() // sum() returns Object
myStringList << "result-${name}".toString()                    // GString is not String
myMap.computeIfAbsent(key) { new CopyOnWriteArrayList<SomeType>() } // not { [] }
```

## Troubleshooting

**Observer crashes are silent.** An exception in `onFlowComplete` or
`onProcessComplete` does not fail the run; only the plugin's output is missing.
Always check the log after a test run:

```bash
grep -i "exception\|error" .nextflow.log | grep -v "DEBUG"
```

During development, wrap the body to log errors (optionally rethrow to fail the run):

```groovy
@Override
void onFlowComplete(WorkflowMetadata meta) {
    try { writeOutput(meta) }
    catch (Throwable e) { log.error("nf-my-plugin: failed to write output — ${e.message}", e) }
}
```

- **Plugin not loading:** check `build.gradle` names the entrypoint and extension
  classes, and the version matches in all config files.
- **Function not found:** `@Function` present, method public, plugin enabled
  (`-plugins nf-my-plugin`).
- **Tests failing:** run with `--stacktrace`; check Nextflow version compatibility.

## Related Skills

- `nf-plugin-legacy-migration` — convert legacy plugins to the registry format
- `nextflow-config` — configure plugins in nextflow.config
- `nf-pipeline-design` — pipeline organization
