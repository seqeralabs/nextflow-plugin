<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Tools 4.0 template merge guide

Source: https://nf-co.re/blog/2026/tools-4_0_0
Video: https://youtu.be/LBB9NueK-vk

## What changed in the template

- **Nextflow minimum 25.10.4**; strict syntax enforced via pre-commit hook.
- **`prek` replaces `pre-commit`** (same `.pre-commit-config.yaml` format).
- **Container configs auto-generated** for Docker, Singularity/Apptainer, and per-arch Conda.
- **Apptainer** added alongside Singularity in module templates.
- **Webhook notifications removed**, replaced by the `nf-slack` plugin invoked from GitHub Actions.
- **Contribution guidance** gains AI/LLM instructions.
- **RO-Crate metadata** reads contributors from `manifest.contributors`.
- **Deprecated CLI removed**: `--migrate-pytest`, and prefix-free commands (`nf-core create` must be `nf-core pipelines create`).

## Conflicting files and resolution

| File | Strategy |
|---|---|
| `.nf-core.yml` | Take the higher `nf_core_version`; remove duplicate keys. |
| `README.md` | Accept newer version badges unless the pipeline needs a higher Nextflow. |
| `nextflow.config` | Take higher `nextflowVersion` and the new template plugin section. **Keep** pipeline `params`, `doi`, plugin configs, profiles. |
| `.gitignore` | Accept template additions (lineage metadata); move custom entries to the end. |
| `nf-test.yml` | Accept the NFT bump unless tests need an older pin. |
| `awsfulltest.yml` | Accept the action-ref bump; migrate `hook_url` / `slackreport` to `nf-slack`. |
| `multiqc_config.yml` | Accept single-line YAML; only formatting changed. |
| `modules.json` | Accept FastQC/MultiQC SHA updates; keep custom module entries. |
| `ro-crate-metadata.json` | Take all template changes; auto-generated. |
| Workflow definitions | Accept strict-syntax reformatting; if custom logic fails strict syntax, chain `migrate-nextflow-code`. |
| Contribution guidance | Merge pipeline-specific guidance into the new version; drop obsolete duplicates. |
| `.pre-commit-config.yaml` | Accept the `prek`-compatible config. |

## Gotchas

- **Run `prek install --overwrite` after the merge** to switch git hooks to `prek`.
- **Webhook migration is mandatory**: the template drops the webhook section (`hook_url`, `slackreport`, `adaptivecard`); move to `nf-slack`, don't keep it.
- **Strict syntax is required**: run `nextflow lint`, then chain `migrate-nextflow-code` / [schema migration](../../../nextflow-schema/references/nf-schema-migration/README.md) for residual failures.
- **Update prefix-free commands** in docs, scripts and CI (`nf-core lint` → `nf-core pipelines lint`).
- **`--migrate-pytest` is gone**: convert pytest tests to `nf-test` outside the sync PR.
