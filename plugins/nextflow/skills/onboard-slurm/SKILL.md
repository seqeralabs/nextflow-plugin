---
name: onboard-slurm
description: Onboard a Slurm HPC cluster to Nextflow Platform as a Slurm compute environment. Use when the user wants to connect a Slurm cluster to Seqera, set up SSH, managed identity, or Tower Agent credentials for an HPC cluster, configure Slurm partitions as Seqera head and compute queues, or run pipelines on Slurm through Seqera.
---

# Onboard a Slurm Cluster to Nextflow Platform

Platform submits the Nextflow head job to the cluster, which then submits tasks with `sbatch`. For Platform calls, read the [MCP connection](../launch-workflow/references/seqera-mcp/README.md) reference and confirm every request body with `search_seqera_api`. Docs: https://docs.seqera.io/platform-cloud/compute-envs/hpc — they win over this file.

Run cluster commands where the user can see them. Show anything that writes files, keys or permissions and wait for a yes.

## 1. Workspace and connection method

List workspaces and existing CEs (`platform_list_compute_envs`); record the `workspaceId`. Choose how Platform reaches the cluster:

| Method | How | Use when |
|---|---|---|
| Managed identity | SSH as each user's own Linux account | several users; per-user accounting. Org owner creates it |
| SSH credential | SSH with one shared key | one user or a service account |
| Tower Agent | agent on the cluster connects out to Platform | login node not reachable from the internet |

SSH methods need inbound SSH to the login node from Platform (ask Seqera support for source IPs if the firewall needs them). Tower Agent needs only outbound HTTPS.

## 2. Check the cluster

```bash
sinfo -s; squeue -u $USER
nextflow -version; java -version     # Nextflow on PATH for non-interactive shells; Java 17+
curl -sI https://api.cloud.seqera.io | head -1
sbatch -p <head-partition> --wrap 'sbatch -p <compute-partition> --wrap hostname && squeue -u $USER'
```

The last line proves the head partition can submit jobs; confirm the inner job ran. Docs require Nextflow 21.02.0-edge or later; recommend a current release (the `install-nextflow` skill), or load it in the pre-run script. Compute nodes need outbound HTTPS to Platform and a shared filesystem with the login node.

Pick a **head partition** (long wall time, low CPU), a **compute partition**, and an absolute **work directory** on shared storage. Create the work directory first: Tower Agent doesn't create directories. For managed identities, all users need a shared group with write access:

```bash
chgrp -R <group> <workdir>; chmod -R g+wxs <workdir>; setfacl -Rdm g::rwX <workdir>
```

## 3. Credential

The user creates these; never take private keys or tokens in the chat.

**SSH** — the user runs `ssh-keygen -t ed25519 -f ~/.ssh/seqera_hpc` and `ssh-copy-id -i ~/.ssh/seqera_hpc.pub <user>@<login-node>`, then **Credentials** > **Add credentials** > **SSH** and pastes the private key (with its BEGIN/END lines) and passphrase. Everyone in the workspace shares this identity; the Linux username goes on the CE.

**Managed identity** — Organization > **Managed identities** > **Add managed identity**: Cluster name, Provider **Slurm**, Hostname (login node FQDN), Port 22 > **Add cluster**. Then **Edit** > **Users** > **Add credentials**: each user adds their Linux username, private key and passphrase. At least one user must be added before a CE can use it.

**Tower Agent** — in order; Platform validates the CE through the running agent:
1. The user creates a personal access token (**Your tokens** > **Add token**).
2. **Credentials** > **Add credentials** > **Tower Agent**; note the connection ID. **Shared agent** runs everyone's jobs as the agent's Linux user; leave it off for per-user identity.
3. On the login node, inside `tmux`:
   ```bash
   curl -fSL https://github.com/seqeralabs/tower-agent/releases/latest/download/tw-agent-linux-x86_64 > tw-agent && chmod +x tw-agent
   export TOWER_ACCESS_TOKEN=<token>
   ./tw-agent <connection-id> --work-dir=/scratch/$USER/seqera/work
   ```
   Enterprise adds `--url=<api-endpoint>`. Keep it running and restart it after reboots.

Record the `credentialsId` (SSH, Tower Agent; providers `ssh`, `tw-agent`) or the organization's `managedIdentityId`; the CE takes `managedIdentityId`, not `credentialsId`.

## 4. Compute environment

Build the body for `platform_create_compute_env` and show it to the user before submitting:

| Setting | API field | Value |
|---|---|---|
| Platform | `platform` | `slurm-platform` |
| Work, launch dir | `workDir`, `launchDir` | launch defaults to work |
| Login node | `hostName`, `userName`, `port` | SSH credential: host, Linux user, 22 |
| Queues | `headQueue`, `computeQueue` | partitions from step 2 |
| Queue size | `maxQueueSize` | at or below `sacctmgr show assoc user=$USER format=MaxSubmit` |
| Head job options | `headJobOptions`, `propagateHeadJobOptions` | e.g. `--time=7-00:00:00 --mem=8G --cpus-per-task=2`; can't be overridden at launch |
| Pre-run script | `preRunScript` | e.g. `module load nextflow java` |
| Nextflow config | `nextflowConfig` | e.g. `apptainer.enabled = true` |
| Env vars | `environment` (`head`/`compute`) | e.g. `NXF_OPTS=-Xms1g -Xmx6g` on the head job; not editable later, no secrets |

## 5. Verify

Hand off to the `launch-workflow` skill to run `https://github.com/nextflow-io/hello`. No start: check `squeue` as that user, the head partition and `nextflow` on PATH. Head job runs but no tasks: compute nodes can't `sbatch`, or queue size exceeds `MaxSubmit`. No progress in Platform: outbound HTTPS is blocked.

## Critical Rules

1. **CONFIRM** cluster changes before running them.
2. **NEVER handle secrets** — keys, passphrases and tokens stay with the user.
3. **CHECK compute nodes can run `sbatch`** and `nextflow` is on PATH.
4. **CREATE the work directory** first.
5. **USE managed identities** for several users.
6. **SHOW the CE config** before creating it.
7. **VERIFY** with a successful test run.
