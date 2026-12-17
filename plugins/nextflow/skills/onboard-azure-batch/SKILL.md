---
name: onboard-azure-batch
description: Onboard an Azure subscription to Nextflow Platform as an Azure Batch compute environment. Use when the user wants to connect Azure to Seqera, set up an Azure Batch compute environment, create the Batch account, storage account, Entra service principal, managed identity, or credentials Seqera needs for Azure, or run pipelines on Azure through Seqera.
---

# Onboard Azure Batch to Nextflow Platform

Set up a Storage account and container, a Batch account with quota, a Platform Azure credential, and an Azure Batch compute environment (CE). For Platform calls, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference and confirm every request body with `search_seqera_api`. Docs: https://docs.seqera.io/platform-cloud/compute-envs/azure-batch — they win over this file.

Show every command that creates or changes Azure resources and wait for the user's yes.

## 1. Workspace and decisions

List workspaces and existing CEs (`platform_list_compute_envs`); record the `workspaceId`. Check `az account show` and confirm the subscription. Agree on:

- **Region** — Storage and Batch accounts must match.
- **Credential** — Entra service principal (recommended; required for subnets and managed identities) or Shared key. The two don't share access, so pick one per CE.
- **Config mode** — Batch Forge (Platform creates `tower-pool-<id>-head` and `-worker`; dedicated nodes only) or Manual (existing pool; for low-priority nodes or custom images).
- **VM size** — an E-series `d` size such as `Standard_E16d_v5` (local temp disk, good for Fusion).
- **Networking** — default, or a VNet subnet.
- **Wave + Fusion v2** — on.

## 2. Storage and Batch accounts

```bash
az group create --name <rg> --location <region>
az storage account create --name <storageacct> --resource-group <rg> --location <region> \
  --sku Standard_LRS --kind StorageV2 --allow-shared-key-access true --public-network-access Enabled
az storage container create --name <container> --account-name <storageacct> --auth-mode login
az batch account create --name <batchacct> --resource-group <rg> --location <region> --storage-account <storageacct>
az batch account show -n <batchacct> -g <rg> --query allowedAuthenticationModes   # must include SharedKey
```

Storage needs shared key access, public network access from all networks (Forge requirement), and Microsoft-managed keys. `--auth-mode login` needs Storage Blob Data Contributor for the signed-in user; otherwise create the container in the portal. Forge needs pool allocation mode **Batch service** (the default).

**Quota** — new accounts often can't create VMs:

```bash
az batch account show -n <batchacct> -g <rg> --query "{pools:poolQuota, jobs:activeJobAndJobScheduleQuota, \
  perFamilyEnforced:dedicatedCoreQuotaPerVmFamilyEnforced, perFamily:dedicatedCoreQuotaPerVmFamily}"
```

Suggested minimums: 50 pools, 100 active jobs and schedules, and dedicated vCPUs for the series (e.g. EDv5 192). Each running Nextflow process uses one Batch job. To raise them: Batch account > **Quotas** > **Request quota increase** > type **Batch** (may need a support ticket).

## 3. Entra service principal and managed identity

`az ad sp create-for-rbac --name seqera-platform` prints a client secret, so **the user runs it** in their own terminal (or registers the app in the portal). Then assign roles to the app ID:

```bash
az role assignment create --assignee <client-id> --role "Storage Blob Data Contributor" --scope <storage-account-id>
az role assignment create --assignee <client-id> --role "Azure Batch Data Contributor" --scope <batch-account-id>
```

Only when used: **Network Contributor** (or `Microsoft.Network/virtualNetworks/subnets/join/action`) on the VNet for a subnet, and **Managed Identity Operator** on each managed identity.

**Managed identity** (Entra only; Nextflow 24.06.0-edge+; recommended) lets nodes reach Storage and ACR without keys. Create it with `az identity create`, grant it Storage Blob Data Contributor on the storage account and AcrPull on any ACR, and record its client ID and resource ID. One identity can serve both pools. A misconfigured identity fails the run; Platform won't fall back to keys.

## 4. Credential

Both types hold secrets, so **the user enters them** in **Credentials** > **Add credentials** > **Azure**:

- **Shared key** — Batch account name and key; Storage account name and key. API provider `azure`.
- **Entra** — Batch and Storage account names, Tenant ID, Client ID, Client secret. API provider `azure_entra`.

Give them the account names; never take keys or secrets in the chat. Record the `credentialsId`. Rotating a key in Azure later invalidates a Shared key credential.

## 5. Compute environment

Build the body for `platform_create_compute_env` and show it to the user before submitting:

| Setting | API field | Value |
|---|---|---|
| Platform | `platform` | `azure-batch` |
| Region, work dir | `region`, `workDir` | `az://<container>/work` |
| Wave, Fusion v2 | `waveEnabled`, `fusion2Enabled` | on; production Fusion: `Standard_E16d_v5`+ with ≥200 GB temp disk, no Premium SSDv2/Ultra |
| VM type, count | `forge.vmType`, `forge.vmCount` | set the type explicitly (docs and API disagree on the default) |
| Autoscale | `forge.autoScale` | on (0 → VM count) |
| Head job | `headJobCpus`, `headJobMemoryMb` | min 3584 MiB |
| Subnet | `subnetId` | Entra only; Forge pools then get no public IPs (`usePrivateAddress: true`), so the subnet needs NAT |
| Managed identity | `managedIdentityClientId`, `managedIdentityHeadResourceId`, `managedIdentityPoolClientId`, `managedIdentityPoolResourceId` | resource IDs required for Forge |
| Registry credentials | `forge.containerRegIds` | ACR in the same region |
| Dispose resources | `forge.disposeOnDeletion` | on |
| Max wallclock | `jobMaxWallClockTime` | default `7d`, max 180 days |
| Token duration | `tokenDuration` | **default `12h`** — set it to the longest run (e.g. `7d`) |
| Job cleanup | `deleteJobsOnCompletionEnabled`, `deleteTasksOnCompletion`, `terminateJobsOnCompletion` | defaults off / on / on |

**Manual** — the user creates the pool ([pool setup](https://docs.seqera.io/platform-cloud/compute-envs/azure-batch#create-a-nextflow-compatible-azure-batch-pool)): image `microsoft-dsvm` / `ubuntu-hpc` / `2204`, Docker-compatible containers, autoscale evaluated every 5 minutes, task slots = vCPUs, and without Fusion a start task installing `azcopy` from `https://nf-xpack.seqera.io/azcopy/linux_amd64_10.8.0/azcopy`. Set the VNet on the pool itself. The CE then takes the pool name, the identity's client ID if attached, and a Jobs cleanup policy.

CE environment variables can't be edited later; keep secrets in pipeline secrets.

## 6. Verify

Poll until `AVAILABLE`. On `ERRORED` or `INVALID`, read the message: quota, Storage public access off, missing Network Contributor or Managed Identity Operator, no NAT on a private subnet, or a rotated key. Hand off to the `launch-workflow` skill to run `https://github.com/nextflow-io/hello`. If nodes can't pull images, check outbound access to registries, Azure Storage and Platform.

## Critical Rules

1. **CONFIRM** every Azure change before running it.
2. **NEVER handle secrets** — keys and client secrets go from the user into the Platform UI; don't run commands that print them.
3. **MATCH regions** for Storage and Batch.
4. **CHECK quota** before creating the CE.
5. **SET Token duration** to cover the longest run; `12h` cuts off longer pipelines.
6. **USE Entra** for subnets or managed identities.
7. **SHOW the CE config** before creating it.
8. **VERIFY** — `AVAILABLE` plus a successful test run.
