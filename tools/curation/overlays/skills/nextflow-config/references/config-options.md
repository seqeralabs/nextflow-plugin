<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Configuration options index

Compact index of Nextflow config scopes and option names. For descriptions,
defaults and version notes, read the official reference:
<https://www.nextflow.io/docs/latest/reference/config.html>. Each scope has an
anchor named after it, e.g. `#aws`, `#executor`, `#wave`. Process directives
(`cpus`, `memory`, `resourceLimits`, ...) are documented in the process reference,
not here.

Only use option names listed here or in the official reference; do not guess.

## Unscoped

`bucketDir`, `cleanup`, `outputDir` (24.10+), `resume`, `workDir`.

- `cleanup = true` deletes the run's work files on success, which disables `-resume`
  for that run. Not supported for remote (S3/GCS/Azure) work directories.

## `apptainer` / `singularity`

Container runtime settings for Apptainer and Singularity.

`autoMounts`, `cacheDir`, `enabled`, `engineOptions`, `envWhitelist`, `libraryDir`,
`noHttps`, `ociAutoPull`, `pullTimeout`, `registry`, `runOptions`;
Singularity only: `ociMode`.

- `autoMounts` defaults to `true` (since 23.09) and needs `user bind control`.
- `cacheDir`/`libraryDir` must be a shared folder visible to all compute nodes on a
  cluster.
- `runOptions` are passed to `singularity exec` / `apptainer exec`;
  `engineOptions` go before the subcommand (`singularity [OPTIONS]`).
- `registry` is a host name without `http://`.
- Leave `ociAutoPull` and `ociMode` off when building native Singularity images with
  Wave.

## `aws`

AWS credentials, AWS Batch and S3 client settings. Anchor `#aws`.

- Top level: `accessKey`, `secretKey`, `profile`, `region`.
- `aws.batch.*`: `cliPath`, `delayBetweenAttempts`, `executionRole`,
  `forceGlacierTransfer` (26.04+), `jobRole`, `logsGroup`, `maxParallelTransfers`,
  `maxSpotAttempts`, `maxTransferAttempts`, `platformType`, `retryMode`,
  `schedulingPriority`, `shareIdentifier`, `terminateUnschedulableJobs`, `volumes`.
- `aws.client.*`: `anonymous`, `connectionTimeout`, `endpoint`, `maxConnections`,
  `maxDownloadHeapMemory`, `maxErrorRetry`, `minimumPartSize`, `multipartThreshold`,
  `protocol`, `proxyHost`, `proxyPassword`, `proxyPort`, `proxyScheme`,
  `proxyUsername`, `requesterPays`, `s3Acl`, `s3PathStyleAccess`, `signerOverride`,
  `socketSendBufferSizeHint`, `socketRecvBufferSizeHint`, `socketTimeout`,
  `storageClass`, `storageEncryption`, `storageKmsKeyId`, `targetThroughputInGbps`,
  `userAgent`, `uploadChunkSize`, `uploadMaxAttempts`, `uploadMaxThreads`,
  `uploadRetrySleep`, `uploadStorageClass`.

Notes:
- `aws.batch.cliPath` is the AWS CLI path inside the host AMI, not on the launch
  machine. Set it only when the AMI has the CLI at a non-default location and you are
  not using Fusion.
- `aws.batch.volumes` is a list of host-to-container mounts (`'/host:/container'`,
  optional `:ro`); pick paths from the user's environment.
- `aws.batch.maxSpotAttempts` defaults to `0` (since 24.08), so spot reclaims are
  not retried unless set.
- `aws.batch.executionRole` is required for Fargate (`platformType = 'fargate'`).
- Prefer the user's AWS profile or instance role over `accessKey`/`secretKey` in
  config files.

## `azure`

Azure Batch, Blob Storage and authentication. Anchor `#azure`.

- `azure.activeDirectory.*`: `servicePrincipalId`, `servicePrincipalSecret`, `tenantId`.
- `azure.azcopy.*`: `blobTier`, `blockSize`.
- `azure.batch.*`: `accountKey`, `accountName`, `allowPoolCreation`, `autoPoolMode`,
  `copyToolInstallMode`, `deleteJobsOnCompletion`, `deletePoolsOnCompletion`,
  `deleteTasksOnCompletion`, `endpoint`, `jobMaxWallClockTime`, `location`,
  `poolIdentityClientId`, `terminateJobsOnCompletion`.
- `azure.batch.pools.<name>.*`: `autoScale`, `fileShareRootPath`, `lowPriority`,
  `maxVmCount`, `mountOptions`, `offer`, `privileged`, `publisher`, `runAs`,
  `scaleFormula`, `scaleInterval`, `schedulePolicy`, `sku`, `startTask.privileged`,
  `startTask.script`, `virtualNetwork`, `vmCount`, `vmType`.
- `azure.managedIdentity.*`: `clientId`, `system`.
- `azure.registry.*`: `password`, `server`, `userName`.
- `azure.retryPolicy.*`: `delay`, `jitter`, `maxAttempts`, `maxDelay`.
- `azure.storage.*`: `accountKey`, `accountName`, `sasToken`, `tokenDuration`,
  `fileShares.<name>.mountOptions`, `fileShares.<name>.mountPath`.

## `charliecloud`

`cacheDir`, `enabled`, `envWhitelist`, `pullTimeout`, `registry`, `runOptions`,
`temp`, `writableInputMounts`, `writeFake`.

## `conda`

`cacheDir`, `channels`, `createOptions`, `createTimeout`, `enabled`, `useMamba`,
`useMicromamba`. `cacheDir` must be shared across nodes on a cluster.

## `dag` / `report` / `timeline` / `trace`

Execution reports. All four have `enabled`, `file`, `overwrite`.
Extra: `dag.depth`, `dag.direction`, `dag.verbose` (format inferred from `dag.file`
extension: `dot`, `gexf`, `html`, ...); `trace.fields`, `trace.raw`, `trace.sep`.

## `docker` / `podman`

Docker: `enabled`, `engineOptions`, `envWhitelist`, `fixOwnership`, `legacy`,
`mountFlags`, `registry`, `registryOverride`, `remove`, `runOptions`, `sudo`,
`temp`, `tty`, `writableInputMounts`.
Podman: `enabled`, `engineOptions`, `envWhitelist`, `mountFlags`, `registry`,
`remove`, `runOptions`, `temp`.

- `runOptions` are extra `docker run` / `podman run` flags, e.g.
  `'-u $(id -u):$(id -g)'` to avoid root-owned outputs. Use single quotes so `$(...)`
  is not interpolated by Groovy.
- `engineOptions` go before `run` (`docker [OPTIONS] run`).

## `env`

Environment variables exported to **tasks**, not to Nextflow itself:
`env.FOO = 'x'` or `env { FOO = 'x' }`. Set Nextflow variables such as `NXF_VER` in
the launch shell instead. `$HOME`/`$PATH` are expanded at launch; escape as `\$PATH`
to expand at task run time.

## `executor`

Executor behaviour. Anchor `#executor`.

`account`, `cpus`, `dumpInterval`, `exitReadTimeout`, `jobName`, `killBatchSize`,
`memory`, `name`, `perCpuMemAllocation`, `onlyJobState`, `perJobMemLimit`,
`perTaskReserve`, `pollInterval`, `queueGlobalStatus`, `queueSize`,
`queueStatInterval`, `submitRateLimit`, `retry.delay`, `retry.jitter`,
`retry.maxAttempts`, `retry.maxDelay`, `retry.reason`.

Notes:
- `queueSize` is the max number of tasks submitted/running at once (`0` = no limit).
  Defaults: cloud batch executors `1000`, grid and Kubernetes `100`; local has none.
- `pollInterval` defaults: cloud batch `10s`, grid and Kubernetes `5s`, local
  `100ms`. Raise it (and `queueStatInterval`) on busy HPC schedulers.
- `submitRateLimit` takes a rate string such as `'10sec'` or `'50/2min'`.
- `cpus` and `memory` apply only to the local executor; they cap the whole machine,
  not a task. Task resources belong in `process`.
- `perCpuMemAllocation` and `onlyJobState` are SLURM-only; `perJobMemLimit` and
  `perTaskReserve` are LSF-only; `account` is SLURM/LSF/PBS/PBS Pro.
- `retry.reason` was renamed from `executor.submit.retry.reason` in 25.10.
- Scope settings to one executor with `$name`:
  `executor { $slurm { queueSize = 50 } }` or `executor.$local.cpus = 8`.
- The executor is chosen with `process.executor`; `executor.name` also exists.

## `fusion`

Fusion file system. `cacheSize`, `containerConfigUrl`, `enabled`,
`exportStorageCredentials`, `logLevel`, `logOutput`, `privileged`, `snapshots`,
`tags`.

- Fusion needs Wave: set both `fusion.enabled = true` and `wave.enabled = true`, with
  an object-storage `workDir` (e.g. `s3://...`).
- `exportStorageCredentials` writes credentials into the task launcher script; use
  only for testing.
- `privileged = false` works only on Kubernetes with a FUSE device plugin.
- `snapshots` (spot-reclaim restore) is AWS Batch only.

## `google`

Google Cloud Batch and Storage. Anchor `#google`.

- Top level: `enableRequesterPaysBuckets`, `httpConnectTimeout`, `httpReadTimeout`,
  `location`, `project`.
- `google.batch.*`: `allowedLocations`, `autoRetryExitCodes`, `bootDiskImage`,
  `bootDiskSize`, `cpuPlatform`, `gcsfuseOptions`, `logsPath`, `maxSpotAttempts`,
  `network`, `networkTags`, `serviceAccountEmail`, `spot`, `subnetwork`,
  `usePrivateAddress`.
- `google.storage.retryPolicy.*`: `maxAttempts`, `maxDelay`, `multiplier`.
- `google.batch.maxSpotAttempts` defaults to `0`; `usePrivateAddress = true` blocks
  pulls from registries outside Google.

## `k8s`

Kubernetes execution. `autoMountHostPaths`, `cleanup`, `client`,
`clientRefreshInterval`, `computeResourceType`, `context`, `cpuLimits`,
`fetchNodeName`, `fuseDevicePlugin`, `httpConnectTimeout`, `httpReadTimeout`,
`imagePullPolicy`, `launchDir`, `namespace`, `pod`, `projectDir`, `runAsUser`,
`securityContext`, `serviceAccount`, `storageClaimName`, `storageMountPath`,
`storageSubPath`, `workDir`, `debug.yaml`, `retryPolicy.delay`,
`retryPolicy.jitter`, `retryPolicy.maxAttempts`, `retryPolicy.maxDelay`.
`launchDir`, `projectDir` and `workDir` must be on a shared persistent volume.

## `lineage`

`enabled`, `store.location`.

## `mail` / `notification`

Mail: `debug`, `from`, `smtp.host`, `smtp.password`, `smtp.port`, `smtp.user`,
`smtp.proxy.host`, `smtp.proxy.port`, `smtp.*` (any JavaMail property).
Notification: `attributes`, `enabled`, `from`, `template`, `to`.

## `manifest`

Pipeline metadata. `author`, `contributors`, `defaultBranch`, `description`,
`docsUrl`, `doi`, `gitmodules`, `homePage`, `icon`, `license`, `mainScript`,
`name`, `nextflowVersion`, `organization`, `recurseSubmodules`, `version`.

- `nextflowVersion` accepts constraints such as `'>=25.10'`, `'25.10+'`, or a `!`
  prefix (`'!>=25.10'`) to stop the run when the version does not match.

## `nextflow`

`retryPolicy.delay`, `retryPolicy.jitter`, `retryPolicy.maxAttempts`,
`retryPolicy.maxDelay` for retryable operations such as publishing (moved here from
`workflow.output.retryPolicy` in 25.06).

## `sarus` / `shifter`

Sarus: `enabled`, `envWhitelist`, `runOptions`, `tty`. Shifter: `enabled`,
`envWhitelist`.

## `spack`

`cacheDir`, `checksum`, `createTimeout`, `enabled`, `parallelBuilds`.

## `tower`

Nextflow Platform (Seqera) monitoring. `accessToken`, `computeEnvId`, `enabled`,
`endpoint`, `workspaceId`.

- Never hard-code `accessToken` in a committed config. Export `TOWER_ACCESS_TOKEN`
  in the launch environment (Nextflow reads it when `accessToken` is unset), or use
  `secrets.TOWER_ACCESS_TOKEN`.
- `workspaceId` can come from `TOWER_WORKSPACE_ID`; the config value wins.
- `endpoint` defaults to `https://api.cloud.seqera.io`; set it for Enterprise.

## `wave`

Wave containers. Anchor `#wave`.

`enabled`, `endpoint`, `freeze`, `mirror`, `strategy`, `build.cacheRepository`,
`build.compression.mode`, `build.compression.level`, `build.compression.force`,
`build.conda.baseImage`, `build.conda.basePackages`, `build.conda.commands`,
`build.conda.mambaImage`, `build.repository`, `build.template`,
`httpClient.connectTimeout`, `httpClient.maxRate`, `retryPolicy.delay`,
`retryPolicy.jitter`, `retryPolicy.maxAttempts`, `retryPolicy.maxDelay`,
`scan.allowedLevels`, `scan.mode`.

- `wave.enabled = true` is required for Wave and for Fusion. It still needs a
  container engine (`docker.enabled`, `singularity.enabled`, ...) for local/HPC runs.
- `strategy` defaults to `'container,dockerfile,conda'`; put `conda` first to build
  from each process's `conda` directive.
- `freeze` requires `build.repository` (and ideally `build.cacheRepository`);
  `mirror` requires `build.repository`, works only with `strategy = 'container'`,
  and cannot be combined with `freeze`. Registry auth is handled by the
  infrastructure or Platform credentials.
- `scan.allowedLevels` requires `scan.mode = 'required'`.

## `workflow`

`failOnIgnore`, `onComplete`, `onError` (handlers deprecated in 25.10),
`output.contentType`, `output.copyAttributes`, `output.enabled`,
`output.ignoreErrors`, `output.mode`, `output.overwrite`, `output.storageClass`,
`output.tags`.

- `output.mode` defaults to `'symlink'`; use `'copy'` for outputs that must outlive
  the work directory. `'move'` only for files no downstream process uses.
- `output.overwrite` values: `false`, `true`, `'deep'`, `'lenient'`, `'standard'`
  (default).
