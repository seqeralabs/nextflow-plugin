---
name: onboard-aws-batch
description: Onboard an AWS account to Nextflow Platform as an AWS Batch compute environment. Use when the user wants to connect AWS to Seqera, set up an AWS Batch compute environment, create the IAM policy/role or credentials Seqera needs for AWS, or run pipelines on AWS through Seqera.
---

# Onboard AWS Batch to Nextflow Platform

Set up an S3 work bucket, IAM policy and role, a Platform AWS credential, and an AWS Batch compute environment (CE). For Platform calls, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference and confirm every request body with `search_seqera_api`. Docs: https://docs.seqera.io/platform-cloud/compute-envs/aws-batch — they win over this file.

Show every command that creates or changes AWS resources and wait for the user's yes.

## 1. Workspace and decisions

List the user's workspaces and existing CEs (`platform_list_compute_envs`); record the `workspaceId`. If a working AWS Batch CE exists, ask whether a new one is needed. Check `aws sts get-caller-identity` and confirm the account. Agree on:

- **Region** — where the data lives; bucket, EFS/FSx and CE must match.
- **Work directory** — S3 (recommended; EFS/FSx don't work with Studios).
- **Config mode** — Batch Forge (Platform creates `TowerForge-*` queues and roles; recommended) or Manual (existing queues).
- **Spot or On-Demand**, and **Max CPUs** (start small).
- **Credential** — Role (no static keys; recommended) or Keys.
- **Wave + Fusion v2** — on.

## 2. S3 bucket and IAM policy

```bash
aws s3api create-bucket --bucket <bucket> --region <region> \
  --create-bucket-configuration LocationConstraint=<region>   # omit for us-east-1
```

Offer a lifecycle rule that expires the work prefix after ~30 days.

**Forge**: use the full policy from `https://raw.githubusercontent.com/seqeralabs/docs/master/platform-cloud/docs/compute-envs/_policies/aws-batch-full-policy.json`. It covers Batch create/update/delete on `TowerForge-*` resources plus describe/submit/cancel, launch templates and specific `ec2:Describe…` actions, `iam:PassRole` limited to the Batch/EC2/ECS-tasks services, optional `TowerForge-*` role management, logs, S3, SSM, and optional EFS/FSx/Secrets Manager/lineage statements. Keep the `TowerForge-` scoping (the prefix is fixed). If PassRole is scoped to role ARNs, keep `ecs-tasks.amazonaws.com` and the Fargate/execution roles. A tightened Forge policy still needs `batch:DescribeJobQueues` and `batch:DescribeComputeEnvironments`.

**Manual**: `batch:DescribeJobs`, `DescribeJobDefinitions`, `RegisterJobDefinition`, `SubmitJob`, `CancelJob`, `TagResource`, `TerminateJob` (plus `DescribeJobQueues` for the dropdown), logs read, and S3 on the work bucket. Queues, Batch CEs, roles and a launch template with the AWS CLI must exist first ([manual setup](https://docs.seqera.io/platform-cloud/enterprise/advanced-topics/manual-aws-batch-setup)).

Offer to scope S3 to the buckets in use. Create a **managed** policy (inline user policies cap at 2048 characters):

```bash
aws iam create-policy --policy-name seqera-forge-policy --policy-document file://seqera-forge-policy.json
```

## 3. Role and credential

**Role mode** — order matters, because Platform generates the External ID only when the credential is saved, and the credential needs the role ARN:

1. Copy the trust policy from the docs ("IAM role-based credential creation"), leaving `<EXTERNAL_ID>` as a placeholder. For Seqera Cloud it trusts `arn:aws:iam::161471496260:role/SeqeraPlatformCloudAccessRole` for `sts:AssumeRole` (conditioned on `sts:ExternalId`) and `sts:TagSession`; Enterprise trusts its own role.
2. ```bash
   aws iam create-role --role-name seqera-platform-role --assume-role-policy-document file://seqera-trust-policy.json
   aws iam attach-role-policy --role-name seqera-platform-role --policy-arn arn:aws:iam::<account-id>:policy/seqera-forge-policy
   ```
3. Create the credential (`platform_create_credentials`) with query `workspaceId=<id>&useExternalId=true` and body `provider: "aws"`, `keys: {"mode": "role", "assumeRoleArn": "<role-arn>"}`. Without `useExternalId=true` no External ID is generated. Read `keys.externalId` back.
4. Put it in the trust policy: `aws iam update-assume-role-policy --role-name seqera-platform-role --policy-document file://seqera-trust-policy.json`. Pre-flight checks can't see a missing External ID; it fails at first launch.

**Keys mode** — create the user and attach the policy (`aws iam create-user`, `aws iam attach-user-policy`). The user creates the access key in the IAM console and enters it in Platform themselves: **Credentials** > **Add credentials** > **AWS**, mode **Keys**. Never run `aws iam create-access-key` or handle keys. An optional **Assume role** shows a **Generate External ID** switch; the user then needs `sts:AssumeRole` on that role.

Record the `credentialsId`.

## 4. Compute environment

Build the body for `platform_create_compute_env` and show it to the user before submitting:

| Setting | API field | Value |
|---|---|---|
| Platform | `platform` | `aws-batch` |
| Region, work dir | `region`, `workDir` | `s3://<bucket>/work` (or EFS/FSx path ending `/work`) |
| Wave, Fusion v2 | `waveEnabled`, `fusion2Enabled` | on (Fusion needs Wave) |
| Fast instance storage | `nvnmeStorageEnabled` (sic) | Forge + Fusion only; leave instance types empty for NVMe families; never `optimal` |
| Provisioning | `forge.type` | `SPOT` or `EC2`; Spot adds an On-Demand head queue |
| Max CPUs, instance types | `forge.maxCpus`, `forge.instanceTypes` | up to 20 types |
| Fargate head job | `forge.fargateHeadEnabled` | optional; needs Wave, Fusion, Spot; no EFS/FSx or Studios |
| Graviton | `forge.arm64Enabled` | needs Fargate head job; no GPUs |
| GPU | `forge.gpuEnabled` | NVIDIA only; also set GPU instance types |
| Network | `forge.vpcId`, `forge.subnets`, `forge.securityGroups` | blank = region defaults; private subnets need NAT |
| Dispose resources | `forge.disposeOnDeletion` | on |
| Manual queues | `headQueue`, `computeQueue`, `cliPath` | existing queues |
| Head job | `headJobCpus`, `headJobMemoryMb` | min 3584 MiB (4096 with Fargate) |

## 5. Verify

Poll until `AVAILABLE`. On `ERRORED` or `INVALID`, read the message: missing `iam:PassRole`, no read/write on the work dir, bucket in another region, or the 50-queue Batch quota. Then hand off to the `launch-workflow` skill to run `https://github.com/nextflow-io/hello`. Jobs stuck `RUNNABLE` point to Max CPUs, instance availability, or EC2 vCPU quotas.

## Critical Rules

1. **CONFIRM** every AWS change before running it.
2. **NEVER handle secrets** — keys go from the user into the Platform UI. Prefer Role mode.
3. **MATCH regions** for bucket, EFS/FSx and CE.
4. **USE a managed policy** and keep `TowerForge-` scoping.
5. **FINISH the trust policy** — role, then credential with `useExternalId=true`, then write the External ID back. Copy policy JSON from the docs.
6. **SHOW the CE config** before creating it.
7. **VERIFY** — `AVAILABLE` plus a successful test run.
