<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# AWS Batch Compute Environment Setup

**Prerequisites:** AWS account with suitable permissions, AWS CLI configured
(`aws sts get-caller-identity` succeeds), S3 bucket for the work directory.

## 1. Verify AWS Identity and Permissions

```bash
aws sts get-caller-identity
aws batch describe-compute-environments --query 'computeEnvironments[].computeEnvironmentName' --output table 2>&1
aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text
aws s3api head-bucket --bucket <user-selected-bucket>
aws configure get region
```

Batch Forge needs these IAM permissions:

| Service | Permissions | Purpose |
|---------|-------------|---------|
| AWS Batch | Full access (create/describe/update/delete) | Compute envs, queues, jobs |
| EC2 | Launch templates, describe VPCs/subnets/SGs | Forge instance provisioning |
| IAM | PassRole, create instance profiles | Delegate roles to Batch instances |
| S3 | Read/write on work dir bucket | Pipeline work directory |
| CloudWatch Logs | Create/describe log groups | Job log streaming |
| ECS | Describe/register task definitions | Container orchestration |

Optional: EFS / FSx (file system storage), Secrets Manager (pipeline secrets),
SSM (AMI discovery).

## 2. Choose Mode: Forge vs Manual

**Batch Forge (recommended):** Seqera creates the Batch compute environment
(Spot or On-Demand), job queues (head + compute; a separate On-Demand head
queue for Spot), an EC2 launch template with optimized AMI, the IAM instance
profile and execution role, and optionally EFS/FSx and security groups.
Resources are named `TowerForge-*` and can be removed with "Dispose Resources".
Forge needs only AWS credentials (keys or IAM role), region, S3 work directory,
and optionally VPC, subnets and instance types.

**Manual:** the user pre-creates all Batch infrastructure and provides queue ARNs:

```bash
aws batch describe-job-queues \
  --query 'jobQueues[].{Name:jobQueueName,State:state,Status:status}' --output table
aws batch describe-compute-environments \
  --query 'computeEnvironments[].{Name:computeEnvironmentName,State:state,Status:status,Type:type}' --output table
```

## 3. Configure Work Storage

Use the user's selected bucket and work-storage reference; don't prescribe a
bucket name or prefix. Verify access and region consistency, and create storage
only on request. Test write access with an approved temporary object and remove
only that object. Scope any lifecycle cleanup to user-confirmed intermediate
data and retention period.

## 4. VPC and Networking (Optional for Forge)

Forge uses the default VPC unless told otherwise. For custom networking:

```bash
aws ec2 describe-vpcs \
  --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock,Default:IsDefault,Name:Tags[?Key==`Name`].Value|[0]}' --output table
aws ec2 describe-subnets --filters "Name=vpc-id,Values=<vpc_id>" \
  --query 'Subnets[].{ID:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock,Name:Tags[?Key==`Name`].Value|[0]}' --output table
aws ec2 describe-security-groups --filters "Name=vpc-id,Values=<vpc_id>" \
  --query 'SecurityGroups[].{ID:GroupId,Name:GroupName}' --output table
```

If using EFS, create a security group allowing inbound NFS (2049) from itself:

```bash
aws ec2 create-security-group --group-name nextflow-efs-sg \
  --description "NFS access for Nextflow" --vpc-id <vpc_id>
aws ec2 authorize-security-group-ingress --group-id <sg_id> \
  --protocol tcp --port 2049 --source-group <sg_id>
```

## 5. Create Credentials in Seqera

```
# Access keys
platform_create_credentials(
    workspace_id=<ws_id>, name="aws-<account-alias>", provider="aws",
    keys={"accessKey": "<aws_access_key_id>", "secretKey": "<aws_secret_access_key>"}
)

# IAM role (assume role)
platform_create_credentials(
    workspace_id=<ws_id>, name="aws-<account-alias>-role", provider="aws",
    keys={"assumeRoleArn": "arn:aws:iam::<account_id>:role/<role_name>"}
)
```

## 6. Create Compute Environment in Seqera

```
# Forge mode
platform_create_compute_env(
    workspace_id=<ws_id>, name="aws-batch-forge", platform="aws-batch",
    credentials_id="<cred_id>",
    config={
        "region": "us-east-1",
        "workDir": "<user-provided work-storage reference>",
        "forge": {"type": "SPOT", "minCpus": 0, "maxCpus": 500,
                  "instanceTypes": ["optimal"], "disposeOnDeletion": true},
        "waveEnabled": true,
        "fusion2Enabled": true
    }
)

# Manual mode
platform_create_compute_env(
    workspace_id=<ws_id>, name="aws-batch-manual", platform="aws-batch",
    credentials_id="<cred_id>",
    config={
        "region": "us-east-1",
        "computeQueue": "arn:aws:batch:us-east-1:<account>:job-queue/<queue>",
        "headQueue": "arn:aws:batch:us-east-1:<account>:job-queue/<head-queue>",
        "workDir": "<user-provided work-storage reference>"
    }
)
```

| Setting | Default | Notes |
|---------|---------|-------|
| `forge.type` | — | `SPOT` (cheaper) or `EC2` (On-Demand, reliable) |
| `forge.minCpus` | 0 | >0 keeps instances always on (costs money) |
| `forge.maxCpus` | — | Auto-scaling upper bound |
| `forge.instanceTypes` | `["optimal"]` | Or specific types, e.g. `["m5.xlarge", "c5.xlarge"]` |
| `forge.gpuEnabled` | false | GPU instance types |
| `forge.ebsAutoScale` | true | Auto-expand EBS volumes |
| `waveEnabled` | false | Wave containers |
| `fusion2Enabled` | false | Fusion v2 filesystem (needs Wave + NVMe instances) |

## Troubleshooting

```bash
# Credentials
aws sts get-caller-identity
aws batch describe-compute-environments 2>&1
aws sts assume-role --role-arn <arn> --role-session-name test 2>&1   # assume-role trust policy

# Forge failures: Batch service-linked role
aws iam get-role --role-name AWSServiceRoleForBatch 2>&1
# If missing: aws iam create-service-linked-role --aws-service-name batch.amazonaws.com
# Batch quota (default 50 job queues per account)
aws service-quotas get-service-quota --service-code batch --quota-code L-144E0A63 --query 'Quota.Value'
# EC2 Spot instance quota
aws service-quotas get-service-quota --service-code ec2 --quota-code L-34B43A08 --query 'Quota.Value'

# S3: bucket policy and encryption (may affect access)
aws s3api get-bucket-policy --bucket <bucket> 2>&1
aws s3api get-bucket-encryption --bucket <bucket> 2>&1
```

Verify S3 write access with a user-approved temporary object in the selected
bucket; remove only that object.
