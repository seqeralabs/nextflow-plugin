<!-- Modified for the Nextflow plugin: generic host tools and companion guidance. -->

# Nextflow Workflow Writer

Create complete Nextflow workflows by composing validated modules from the [Nextflow Registry](https://registry.nextflow.io). Modules are published under namespaces (e.g. `nf-core/fastqc`); compose modules from any of them.

**Requires Nextflow 26.04 or later** (for the `nextflow module` commands used during validation). Including workflow modules requires **Nextflow 26.10 or later**.

Registry modules come in two kinds (shown as `Kind:` by `nextflow module view`):
- **Process modules** — one tool, e.g. `nf-core/star/align`
- **Workflow modules** — a reusable subworkflow chaining several modules, e.g. `nf-core/fastq_align_star` (STAR alignment + samtools sort/index/stats)

**NEVER write a wrapper workflow just to run or test a single module** — not even when a module run fails. Use the `run-module` skill, which discovers inputs with `nextflow module search/view` and runs `nextflow module run <namespace>/<module>` directly. If a run fails on missing args, run `nextflow module view <module>`, fix the arguments and re-run. Write a workflow only in Step 4, when composing multiple validated modules.

## 4-Step Workflow Creation Process

### Step 1: Identify Modules and Propose Plan

1. Use `nextflow module search <term>` to find Registry modules for each processing step.
2. **Look for workflow modules** that already cover a chain of steps. `nextflow module search` rarely ranks them high enough to appear, so query the registry API with the `kind=Workflow` filter:
   ```bash
   curl -s "https://registry.nextflow.io/api/v1/modules?query=align%20reads%20STAR&kind=Workflow&limit=10" \
     | python3 -c 'import json,sys; [print(r["name"], "-", r["description"]) for r in json.load(sys.stdin)["results"]]'
   ```
   When a workflow module matches a chain of steps in the plan, use it instead of hand-wiring the same process modules.
3. Use `nextflow module view <name>` to understand each module's inputs/outputs (for a workflow module: its `take:` inputs in call order and its `emit:` outputs).
4. **Present a plan** listing each module (marked process or workflow module), the processing sequence, and the data flow between modules (outputs → inputs).

**STOP and wait for user approval before proceeding.**

### Step 2: User Agreement

Address questions or requested changes. Proceed only when the user explicitly agrees.

### Step 3: Validate Modules ONE BY ONE (MANDATORY)

1. Determine appropriate **test data**.
2. For EACH module, sequentially: install and run it with test data via `run-module`, verify the expected outputs, and only then move to the next module.
   - **Untyped workflow modules** (most nf-core ones) fail `nextflow module run` with "cannot be executed directly because it is not typed". This is expected, not a failure to fix: do not stop to ask the user. Record it in the validation record as "validated in Step 4" and move on. It gets validated by the end-to-end run in Step 4.
3. Record ALL module run commands and outputs in a validation record selected by the user.
4. If a command fails, stop and show the user the command and its output before trying something else.

**DO NOT proceed to Step 4 until ALL modules have been individually validated.**

### Step 4: Compose Final Workflow

1. Configure `nextflow.config` with Wave + Conda:
   ```groovy
   wave.enabled = true
   wave.strategy = 'conda,container'
   docker.enabled = true
   ```

2. Write the workflow using **Nextflow managed modules**, which Nextflow downloads and installs from the Registry:
   ```groovy
   include { MODULE_A } from 'nf-core/module_a'
   include { MODULE_B } from 'nf-core/module_b'

   workflow {
       MODULE_A(input_ch)
       MODULE_B(MODULE_A.out.results)
   }
   ```

   Workflow modules use the same include syntax (`include { FASTQ_ALIGN_STAR } from 'nf-core/fastq_align_star'`) and are called with positional arguments in their `take:` order, as listed by `nextflow module view`. For untyped workflow modules, the input descriptions from `nextflow module view` are approximate. Read the installed `modules/<namespace>/<name>/main.nf` to see which process each input feeds, and build the channel shape that process expects (e.g. `[meta, index]` tuples). On first run, Nextflow installs each one under `modules/<namespace>/<name>/` together with its dependencies in a nested `modules/` directory. Commit the `modules/` directory with the pipeline.

3. **Run the complete workflow on the same test data** to validate end-to-end. This is the validation step for any untyped workflow module deferred in Step 3.

## Guidelines

- **Execution:** use `-resume` to reuse cached results; use user-confirmed inputs readable by the intended execution environment.
- **Multiple files:** expand globs to a comma-separated list in double quotes: `--input "file1.fq,file2.fq"`. Use task IDs from stdout to locate outputs in work directories.
- **Include syntax:** `include { MOD } from 'nf-core/module'` is a Nextflow managed module (default; `nf-core` is the namespace — substitute the module's actual namespace). For locally modified modules, use the project's actual module reference rather than assuming a location.
- **Module selection:** prefer an existing workflow module over hand-wiring the process modules it chains; find them with the `kind=Workflow` registry query (Step 1).
- **Debugging:** check the task work directory (`.command.log`, `.command.err`, `.command.out`), confirm inputs exist and are accessible, and check memory/CPU requirements against available resources.

## Quick Reference

```
Step 1: Identify process + workflow modules → Propose plan to user
Step 2: Wait for user agreement
Step 3: Validate ALL modules ONE BY ONE with run-module (untyped workflow modules: defer to Step 4)
Step 4: Compose final workflow (only after Step 3 succeeds)
```
