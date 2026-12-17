---
name: onboard-google-batch
description: Onboard a Google Cloud project to Nextflow Platform as a Google Cloud Batch compute environment. Use when the user wants to connect GCP to Seqera, set up a Google Batch compute environment, create the service accounts, IAM roles, Workload Identity Federation, or credentials Seqera needs for Google Cloud, or run pipelines on GCP through Seqera.
---

# Onboard Google Cloud Batch to Nextflow Platform

Set up APIs, a GCS work bucket, service accounts, a Platform Google credential, and a Google Cloud Batch compute environment (CE). For Platform calls, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference and confirm every request body with `search_seqera_api`. Docs: https://docs.seqera.io/platform-cloud/compute-envs/google-cloud-batch — they win over this file.

Show every command that creates or changes GCP resources and wait for the user's yes.

## 1. Workspace and decisions

List workspaces and existing CEs (`platform_list_compute_envs`); record the `workspaceId`. Check `gcloud auth list` and `gcloud config get-value project`. Agree on:

- **Project** with billing, and a **location** where the Batch API is available (bucket and compute can be in any region).
- **Credential** — Workload Identity Federation (no key; recommended) or a service account JSON key.
- **Service accounts** — separate credential and head job SAs, or one SA with both role sets.
- **Spot** — since Nextflow 24.10 reclamations aren't retried by default; set `errorStrategy = 'retry'` with `maxRetries`. Reclaimed tasks exit 50001.
- **Wave + Fusion v2** — on.

## 2. APIs, bucket, service accounts

```bash
gcloud services enable batch.googleapis.com compute.googleapis.com storage-api.googleapis.com --project <project>
gcloud storage buckets create gs://<bucket> --project <project> --location <region> \
  --default-storage-class STANDARD --uniform-bucket-level-access --public-access-prevention
gcloud iam service-accounts create seqera-platform --project <project>
gcloud iam service-accounts create seqera-head-job --project <project>   # skip for a single SA
```

Never use the default Compute Engine SA (it has `roles/editor`).

**Credential SA**: `roles/batch.jobsEditor` and `roles/logging.viewer` (project); `roles/iam.serviceAccountUser` on the head job SA; `roles/storage.bucketViewer` at project level (Platform needs `storage.buckets.list`, which bucket grants can't give); `roles/storage.objectViewer` on the work and report buckets; `roles/secretmanager.admin` only with Platform secrets.

**Head job SA**: `roles/batch.agentReporter`, `roles/batch.jobsEditor`, `roles/logging.logWriter` (project); `roles/iam.serviceAccountUser` on itself; `roles/storage.objectUser` on work and publish buckets; `roles/storage.objectViewer` on input buckets; `roles/storage.bucketViewer` on work and input buckets when Fusion is on (needs `storage.buckets.get`, or Fusion reports "bucket not found"); `roles/secretmanager.secretAccessor` with secrets; `roles/serviceusage.serviceUsageConsumer` only for requester-pays buckets.

`roles/storage.bucketViewer` is Beta; a custom role with `storage.buckets.get` and `storage.buckets.list` replaces it. Without access restrictions, project `roles/storage.admin` replaces the storage roles. Grant with `gcloud projects add-iam-policy-binding`, `gcloud storage buckets add-iam-policy-binding`, or `gcloud iam service-accounts add-iam-policy-binding`. The person creating the CE needs `roles/batch.jobsEditor` and `roles/iam.serviceAccountViewer` on the project and `roles/iam.serviceAccountUser` on the head job SA.

## 3. Credential

**WIF** — the issuer must exactly match the `issuer` at `<api-url>/.well-known/openid-configuration` (`https://cloud.seqera.io/api` for Seqera Cloud). Get the project number with `gcloud projects describe <project> --format='value(projectNumber)'`.

```bash
gcloud iam workload-identity-pools create seqera-pool --project <project> --location global
gcloud iam workload-identity-pools providers create-oidc seqera-provider --project <project> \
  --location global --workload-identity-pool seqera-pool \
  --issuer-uri "https://cloud.seqera.io/api" --attribute-mapping "google.subject=assertion.sub"
gcloud iam service-accounts add-iam-policy-binding <sa-email> --role roles/iam.workloadIdentityUser \
  --member "principal://iam.googleapis.com/projects/<project-number>/locations/global/workloadIdentityPools/seqera-pool/subject/org:<ORG_ID>:wsp:<WORKSPACE_ID>:workflow"
```

That member limits trust to one workspace (recommended); `principalSet://…/seqera-pool/*` trusts every token the pool accepts. Leave audiences empty, or use the same custom value as the Platform token audience. For Data Explorer, also grant the SA `roles/iam.serviceAccountTokenCreator` on itself.

The credential holds no secret, so create it via the API: `provider: "google"`, keys `serviceAccountEmail`, `workloadIdentityProvider` (`projects/<project-number>/locations/global/workloadIdentityPools/seqera-pool/providers/seqera-provider`), and `tokenAudience` if custom.

**SA key** — the user creates the JSON key (**IAM & Admin > Service Accounts** > **Keys > Add key > Create new key**) and pastes it into **Credentials** > **Add credentials** > **Google** themselves. Platform accepts only `"type": "service_account"` keys with Google `token_uri` and `universe_domain`. Never create or read the key.

Record the `credentialsId`.

## 4. Compute environment

Build the body for `platform_create_compute_env` and show it to the user before submitting:

| Setting | API field | Value |
|---|---|---|
| Platform | `platform` | `google-batch` |
| Location, work dir | `location`, `workDir` | `gs://<bucket>/work` |
| Wave, Fusion v2 | `waveEnabled`, `fusion2Enabled` | on |
| Spot | `spot` | from step 1 |
| Head job SA | `serviceAccount` | **always set** — if empty, a key-based CE runs as the default SA |
| Network | `network`, `subnetwork` | set together; needed for `usePrivateAddress`, `networkTags` |
| Machine type | `machineType` | optional default; per-process `machineType` overrides |
| Templates | `headJobInstanceTemplate`, `computeJobsInstanceTemplate` | optional; override CE values |
| Head job | `headJobCpus`, `headJobMemoryMb` | min 3584 MiB; size below |

Head job sizing (an out-of-memory head job fails the run): up to 100 tasks 2 CPUs / 4 GB; 100–500 tasks 4 / 8 GB; 500+ tasks 8 / 16 GB plus head env var `NXF_JVM_ARGS="-Xms4g -Xmx12g"`.

Fusion: without a template, each task gets a 375 GB scratch disk (`local-ssd` where supported). For files over 100 GB use `disk = [request: 750.GB, type: 'local-ssd']`. A template must include a 375 GB `local-ssd` disk named `fusion`.

CE environment variables can't be edited later; keep secrets in pipeline secrets.

## 5. Verify

Poll until `AVAILABLE`; on `ERRORED` or `INVALID`, read the message. For WIF, `AVAILABLE` only means the credential is well-formed. Hand off to the `launch-workflow` skill to run `https://github.com/nextflow-io/hello`. WIF failures: check SA roles, the `workloadIdentityUser` binding, the issuer URL, then the audience.

## Critical Rules

1. **CONFIRM** every GCP change before running it.
2. **NEVER handle secrets** — no creating or reading SA keys. Prefer WIF.
3. **ALWAYS set the head job SA** on the CE; never use the default Compute Engine SA.
4. **GRANT `storage.buckets.list`** at project level, and `storage.buckets.get` with Fusion.
5. **SIZE the head job** for production.
6. **SHOW the CE config** before creating it.
7. **VERIFY** — `AVAILABLE` plus a successful test run.
