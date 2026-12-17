---
name: ce-credentials-setup
description: >
  Set up Nextflow Platform compute environments (Seqera Compute, AWS Batch, Kubernetes)
  and the cloud or cluster credentials they need. Walks through gathering prerequisites
  — IAM keys, bearer tokens, certificates, regions, work directories — and then
  calling platform_create_credentials and platform_create_compute_env. Use this skill
  whenever a user wants to wire Nextflow Platform to any compute backend, troubleshoots
  a failing CE, asks about Seqera Compute as a managed option, or talks about
  "connecting my AWS account", "adding my cluster", or "using my own compute" — even
  if they don't explicitly say "compute environment" or "credentials".
---
<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->

## Using this skill

Use the tools and runtimes available in the user's session. For Seqera
operations, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md)
reference for discovery and authentication: `platform_*` examples describe API
operations; discover exact names and schemas with `search_seqera_api`, then
invoke `call_seqera_api`. The host manages OAuth. This skill owns provider
prerequisites and compute readiness.

# Compute Environment & Credentials Setup

Gather prerequisites, then create credentials and compute environments (CEs)
on Nextflow Platform; also troubleshoot CE creation failures.

For end-to-end onboarding of a specific backend — cloud or cluster prerequisites, the credential, the compute environment and a test run — use the dedicated skill: `onboard-aws-batch`, `onboard-google-batch`, `onboard-azure-batch`, `onboard-slurm` or `onboard-lsf`. This skill stays the quick reference for Seqera Compute, Kubernetes and CE troubleshooting.

## General Workflow

1. **Identify platform** — ask which cloud/cluster (seqera-compute, aws-batch, k8s, ...).
2. **Gather credentials** — run commands to get keys, tokens, certificates.
3. **Verify locally** — confirm credentials work before sending them to Platform.
4. **Create credentials** — `platform_create_credentials`.
5. **Create compute environment** — `platform_create_compute_env`.

> **Seqera Compute shortcut:** on Seqera Cloud, recommend Seqera Compute as the
> simplest option. It needs only a name and region (no credentials or
> infrastructure), so skip to step 5. Details:
> [seqera-compute.md](references/seqera-compute.md).

## Credential Types Quick Reference

| Provider | Required Values | Verify Command |
|----------|----------------|----------------|
| Seqera Compute | None (fully managed) | N/A |
| AWS | Access Key, Secret Key (or IAM Role ARN) | `aws sts get-caller-identity` |
| Kubernetes | API server URL, Bearer Token, SSL Certificate | `kubectl cluster-info` |
| Container Registry | Registry URL, Username, Password | `docker login <registry>` |
| SSH | Private key, passphrase (optional) | Verify the user-selected host with the approved SSH identity |

## Kubernetes

Needs an API server URL, service account token, CA certificate, and a namespace
with a `ReadWriteMany` PVC.

```bash
kubectl cluster-info                                   # verify access
# Apply the Seqera manifest (namespace, service account, roles). Take the URL from
# https://github.com/seqeralabs/nf-tower-k8s/releases; don't pin `master` (the file has been renamed).
kubectl apply -f <manifest_url_from_latest_release>
kubectl describe secrets/<token-secret-name> -n <tower-namespace>   # bearer token
kubectl cluster-info | grep "Kubernetes control plane"              # API server URL
kubectl config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d  # CA cert
```

Full procedure (RBAC, storage, troubleshooting): [kubernetes.md](references/kubernetes.md).

## AWS Batch

Two modes: **Batch Forge** (Seqera creates resources) or **Manual** (existing
queues). Use Forge unless the team needs explicit IAM control over the queues.

```bash
aws sts get-caller-identity                          # verify access
aws batch describe-compute-environments 2>&1 | head -5   # Batch permissions
aws configure get region
aws ec2 describe-vpcs --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock,Default:IsDefault}' --output table   # optional
aws s3api head-bucket --bucket <user-selected-bucket>   # work-storage access
```

Full procedure (IAM policies, Forge vs Manual, EFS/FSx, Fusion):
[aws-batch.md](references/aws-batch.md).

## Calling MCP Tools

Create credentials, then the CE, both through `call_seqera_api`; the
authenticated MCP connection handles auth, so never pass auth headers yourself.

```json
{
  "service": "platform",
  "api_name": "platform_create_credentials",
  "parameters": {
    "workspaceId": 12345,
    "name": "my-k8s-creds",
    "provider": "k8s",
    "keys": {"token": "<bearer_token>", "certificate": "<ca_cert_pem>"}
  }
}
```

Then pass the returned credentials ID:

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

Confirm exact field names with `search_seqera_api` before calling; the REST
schema and the MCP normalization drift from what's documented here.

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| Invalid credentials | Wrong or expired token | Re-run token extraction, check expiry |
| Permission denied | Missing IAM policy or RBAC role | Check required permissions in the reference |
| Region mismatch | Credential region ≠ CE region | Use consistent regions |
| SSL certificate error | Self-signed, expired, or wrong cert | Re-extract the CA cert from kubeconfig or cluster |
| Connection refused | Wrong API server URL or firewall | Verify with `kubectl cluster-info`, check network |
| Storage not found | PVC missing or misnamed | `kubectl get pvc -n <namespace>` |
| Quota exceeded | AWS Batch queue limit (50/account) | Delete unused CEs or request a quota increase |
