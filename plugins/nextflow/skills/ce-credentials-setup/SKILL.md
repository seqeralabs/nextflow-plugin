---
name: ce-credentials-setup
description: >
  Set up Nextflow Platform compute environments (Seqera Compute, AWS Batch, Kubernetes)
  and the cloud or cluster credentials they need. Walks through gathering prerequisites
  — regions, work directories, IAM roles, cluster access — having the user add the
  credentials in the Seqera Platform web app (or creating them through MCP where the
  connection offers it), then calling platform_list_credentials and
  platform_create_compute_env. Use this skill
  whenever a user wants to wire Nextflow Platform to any compute backend, troubleshoots
  a failing CE, asks about Seqera Compute as a managed option, or talks about
  "connecting my AWS account", "adding my cluster", or "using my own compute" — even
  if they don't explicitly say "compute environment" or "credentials".
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. Establish the
pipeline, input data and execution environment from their request or current
context. Use user-selected locations for files and results. Consult companion
skills, bundled references and optional helpers by name when available.

For Seqera operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) connection reference. Any `platform_*` examples
describe API operations. Discover their exact names and parameter schemas with
`search_seqera_api`, then invoke `call_seqera_api` using those schemas. The host
manages OAuth for the connected MCP server.


# Compute Environment & Credentials Setup

Step-by-step procedures for gathering prerequisites before creating CEs and credentials on Nextflow Platform.

## When to Use

Load this skill when the user wants to:
- Set up a new compute environment on Nextflow Platform
- Create cloud or Kubernetes credentials
- Understand what values are needed for a specific platform
- Troubleshoot CE creation failures (wrong token, missing permissions, etc.)

Read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) connection reference for discovery and authentication. This skill owns provider prerequisites and compute readiness.

## General Workflow

1. **Identify platform** — ask which cloud/cluster (seqera-compute, aws-batch, k8s, etc.)
2. **Check access** — confirm the user's cloud or cluster access works, using commands that don't print secrets (skip for Seqera Compute)
3. **User adds credentials in Platform** — the user enters them in the Seqera Platform web app; see [Adding credentials](#adding-credentials) (skip for Seqera Compute)
4. **Find the credentials ID** — `platform_list_credentials` through discovered MCP operations (skip for Seqera Compute)
5. **Create compute environment** — `platform_create_compute_env` through discovered MCP operations

> **Seqera Compute shortcut:** If the user is on Seqera Cloud and wants the simplest option, recommend Seqera Compute. It only needs a name and region — no credentials, no infrastructure setup. Skip directly to step 5. This is the path with the fewest moving parts and the fewest ways to fail.

## Adding credentials

By default the user adds credentials in the Seqera Platform web app. Send them to their workspace's **Credentials** tab (**Add Credentials**), name the
provider and the fields to fill in, and have them paste secret values (keys, tokens,
certificates, service-account JSON, client secrets) straight into that form. Don't
run commands that print secrets, and don't ask for secret values in the conversation.
Once they say it's saved, find its ID with `platform_list_credentials`.

To rotate a key, the user edits the credentials in the same Platform page.

### Creating credentials through MCP

Some MCP connections also offer `platform_create_credentials` and
`platform_update_credentials`; ChatGPT and Codex connections don't. Check with
`search_seqera_api`. If they aren't offered, use the web app.

If they are offered, you may create credentials through MCP when the user asks to,
for example for an AWS IAM role, where the only value is the role ARN. For secret
values (keys, tokens, certificates, service-account JSON, client secrets), still
recommend the web app. Use MCP only when the user explicitly wants to and supplies the
values themselves, and don't repeat them back.

## Credential Types Quick Reference

The values below go into the Platform credentials form, entered by the user.

| Provider | Values the user enters in Platform | Verify Command |
|----------|----------------|----------------|
| Seqera Compute | None (fully managed) | N/A |
| AWS | Access Key, Secret Key (or IAM Role ARN) | `aws sts get-caller-identity` |
| Kubernetes | API server URL, Bearer Token, SSL Certificate | `kubectl cluster-info` |
| Container Registry | Registry URL, Username, Password | `docker login <registry>` |
| SSH | Private key, passphrase (optional) | Verify the user-selected host with the approved SSH identity |

## Seqera Compute

Fully managed compute — Seqera provisions all infrastructure automatically. No credentials needed.

**Requirements:** Seqera Cloud account only (not available on self-hosted Platform).

Invoke via `call_seqera_api`:

```json
{
  "service": "platform",
  "api_name": "platform_create_compute_env",
  "parameters": {
    "workspaceId": 12345,
    "name": "seqera-compute-eu",
    "platform": "seqeracompute-platform",
    "config": {"region": "eu-west-1"}
  }
}
```

For full configuration options, instance sizes, and troubleshooting: load `seqera-compute.md` via the host's file-reading tool.

## Kubernetes

Requires: API server URL, service account token, CA certificate, namespace with `ReadWriteMany` PVC.

### Quick Setup

```bash
# 1. Verify cluster access
kubectl cluster-info

# 2. Apply Seqera manifest (creates namespace, service account, roles).
#    Find the current URL at https://github.com/seqeralabs/nf-tower-k8s/releases —
#    do not blindly pin `master`, the file has been renamed historically.
kubectl apply -f <manifest_url_from_latest_release>

# 3. Get API server URL
kubectl cluster-info | grep "Kubernetes control plane"
```

The user then gets the service account's bearer token and the cluster CA certificate
in their own terminal and pastes them into the Platform credentials form; the
reference lists the commands for them to run. Don't run those commands yourself.

For full procedure including RBAC, storage setup, and troubleshooting: load `kubernetes.md` via the host's file-reading tool.

## AWS Batch

Two modes: **Batch Forge** (Seqera creates resources automatically) or **Manual** (user provides existing queues).

### Quick Setup (Forge)

```bash
# 1. Verify AWS access
aws sts get-caller-identity

# 2. Check required permissions exist
aws batch describe-compute-environments 2>&1 | head -5

# 3. Identify target region
aws configure get region

# 4. List available VPCs/subnets (optional — Forge uses defaults)
aws ec2 describe-vpcs --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock,Default:IsDefault}' --output table
aws ec2 describe-subnets --query 'Subnets[].{ID:SubnetId,VPC:VpcId,AZ:AvailabilityZone}' --output table

# 5. Verify access to the user's selected work-storage bucket
aws s3api head-bucket --bucket <user-selected-bucket>
```

For full procedure including IAM policies, Forge vs Manual (use Forge unless your team requires explicit IAM control over the Batch queues), EFS/FSx, and Fusion: load `aws-batch.md` via the host's file-reading tool.

## Calling MCP Tools

After the user has added the credentials in Platform, look them up and create the CE. Both go through `call_seqera_api` (the authenticated MCP connection handles authentication — never pass auth headers yourself).

Step 1: Find the credentials the user added.

```json
{
  "service": "platform",
  "api_name": "platform_list_credentials",
  "parameters": {
    "workspaceId": 12345
  }
}
```

Pick the entry by the name and provider the user gave. If it isn't listed, ask the
user to check they saved it in the right workspace.

Step 2: Create compute environment, passing the credentials ID from step 1.

```json
{
  "service": "platform",
  "api_name": "platform_create_compute_env",
  "parameters": {
    "workspaceId": 12345,
    "name": "k8s-prod",
    "platform": "k8s",
    "credentialsId": "<cred_id_from_step_1>",
    "config": {
      "server": "<api_server_url>",
      "namespace": "tower-nf",
      "headServiceAccount": "tower-launcher-sa",
      "storageClaimName": "tower-scratch",
      "storageMountPath": "<user-provided mount location>",
      "workDir": "<user-provided work location>"
    }
  }
}
```

Use `search_seqera_api` to confirm exact field names against the live API before calling — Platform's REST schema evolves and the MCP layer's normalization can drift from what's documented here.

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| Invalid credentials | Wrong token or expired | Ask the user to issue a new token and update the credentials in Platform; check with `platform_validate_credentials` |
| Permission denied | Missing IAM policy or RBAC role | Check required permissions in reference doc |
| Region mismatch | Credential region ≠ CE region | Ensure consistent regions in both |
| SSL certificate error | Self-signed, expired, or wrong cert | Re-extract CA cert from kubeconfig or cluster |
| Connection refused | Wrong API server URL or firewall | Verify URL with `kubectl cluster-info`, check network |
| Storage not found | PVC doesn't exist or wrong name | Verify PVC with `kubectl get pvc -n <namespace>` |
| Quota exceeded | AWS Batch queue limit (50/account) | Delete unused CEs or request quota increase |
