---
name: maintain-nf-core-pipeline
description: >
  Maintain an existing nf-core pipeline: work on the `dev` branch, resolve
  outstanding template-sync PRs, update shared modules from upstream, then
  patch any remaining code. Use whenever the user asks to update, maintain,
  sync, modernize, or contribute to an nf-core pipeline; whenever they
  mention resolving a template sync, a `tools X.Y.Z` merge, or stacked
  template PRs; or when they want to bring an nf-core pipeline up to a
  current tools version. Trigger phrases include "sync the template",
  "resolve the template merge", "update nf-core modules", "modernize
  atacseq", "fix this nf-core pipeline", "rebase against tools 4".
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. Use user-selected
locations for files and results. For Seqera operations, read the
[MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference:
`platform_*` examples describe API operations; discover exact names and schemas
with `search_seqera_api`, then invoke `call_seqera_api`. The host manages OAuth.

# Maintain an nf-core pipeline

Do these steps *in order*: earlier steps fix most problems for free, so
skipping ahead creates code changes that later conflict with a template
sync or module update.

## 1. Work on `dev`, not `main`/`master`

The default branch is the latest release and lags active code by months.
Check out `dev` and target every PR at `dev`. For an unfamiliar pipeline,
read [nf-core-conventions.md](references/nf-core-conventions.md) first
(branch model, file ownership, CLI commands, "don't do" rules).

## 2. Resolve the outstanding template-sync PR

nf-core opens a template-sync PR for each `nf-core/tools` release, and they
stack up. Landing the oldest one usually fixes many maintenance issues.

1. List open PRs labeled `template`, oldest first.
2. Read the tools version from the oldest PR's title (e.g. *"Template
   update for nf-core/tools v4.0.0"*). Read the matching
   [template merge guide](references/template-merges/README.md) before
   touching conflicts; if none exists, resolve from the release post at
   https://nf-co.re/blog.
3. Land the sync on `dev` before anything else.

## 3. Update shared modules

```bash
nf-core modules update --all
```

**Never edit a shared module in place**: the next `update` overwrites it.

## 4. Fix shared modules upstream, not in the pipeline

For a real bug inside a shared module:

1. Edit it in the `nf-core/modules` repo, open a PR, and wait for merge.
2. In the pipeline: `nf-core modules update <name>`.

If the fix is urgent and review is slow, vendor the module to a
user-selected project component with a `// vendored from nf-core/modules#<PR>`
note and a TODO to delete it after upstream merges. Don't fork silently.

## 5. Patch remaining pipeline code

Fix the remaining lint or test failures in the entry workflow and
project-owned workflows; by now they are pipeline-specific.

- Syntax migration: `migrate-nextflow-code` (strict syntax and other
  language changes) and [schema migration](../nextflow-schema/references/nf-schema-migration/README.md) (v2 schema updates).
- Structural analysis of an unfamiliar pipeline: `nf-pipeline-design`.

## References

- Release blog posts: https://nf-co.re/blog
- Sync tutorial: https://nf-co.re/docs/tutorials/sync_a_pipeline
