<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Seqera Compute Environment Setup

Seqera Compute is fully managed: Seqera provisions the AWS account,
credentials, roles, compute environments and S3 work bucket. Only a name and
region are required.

**Requires** a Seqera Cloud account and workspace; it is **not available** on
self-hosted Platform. No AWS account, cloud credentials, S3 bucket, or VPC
setup is needed.

## Configuration Options

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Descriptive name (e.g., "Seqera Compute eu-west-1") |
| `region` | Yes | AWS region for execution |
| `workDir` | No | User-selected suffix appended to managed storage; use the value type the discovered API requires, not a full storage reference. |
| `preRunScript` | No | Literal shell command (not a file path) run before workflow tasks. |
| `postRunScript` | No | Literal shell command run after workflow tasks. |
| `nextflowConfig` | No | Additional Nextflow configuration |
| `environment` | No | Array of `{name, value, head, compute}`: `head` exposes the var to the workflow controller, `compute` to task containers. Most users want both `true`. |

Other optional fields exist (e.g. instance sizing for free-tier vs paid orgs).
Confirm field names against the live API with `search_seqera_api` (e.g.
"create compute env"). Likewise discover the regions operation (e.g. "list
platform regions") rather than relying on fixed names; common regions are
`us-east-1`, `eu-west-1`, `eu-west-2`.

## Create Compute Environment

```
platform_create_compute_env(
    workspace_id=<ws_id>,
    name="seqera-compute-prod",
    platform="seqeracompute-platform",
    config={
        "region": "us-east-1",
        "workDir": "<user-selected storage suffix>",              # optional
        "preRunScript": "export NXF_OPTS='-Xms1g -Xmx4g'",        # optional
        "environment": [                                          # optional
            {"name": "MY_VAR", "value": "my-value", "head": true, "compute": true}
        ]
    }
)
```

Omit `credentials_id`: Seqera Compute uses its own credentials, and passing one
causes a confusing auth error.

## Common Pitfalls

| Symptom | Cause | Fix |
|---------|-------|-----|
| "Platform not available" | Self-hosted Platform | Seqera Compute only works on Seqera Cloud (cloud.seqera.io) |
| Auth/credential error | Passed `credentials_id` | Drop it |
| Platform-ID rejected | Used `"seqera-compute"` or `"seqera_compute"` | The exact ID is `"seqeracompute-platform"` |
| `workDir` validation fails | Value doesn't match the API contract | Confirm the suffix the discovered schema expects |
| Invalid region | Region unsupported | Discover supported regions via `search_seqera_api` |
| Free-tier rejection | Instance size above the free-tier cap | Free-tier orgs get the smallest size; check current limits in the live API |
