<!-- Adapted for the Nextflow plugin: generic host tools and OAuth MCP. -->
# Nextflow Platform Run Debug Workflow

## 1. Resolve the workflow

```text
platform_list_workflows(workspace_id=<id>, max=1)
```

Use the user's run name or workflow ID if given. If no workspace is known, call
`platform_list_user_workspaces` first.

## 2. Get workflow details and progress

```text
platform_get_workflow(workflow_id=<id>, workspace_id=<id>)
platform_get_workflow_progress(workflow_id=<id>, workspace_id=<id>)
```

Check `status`, `exitStatus`, `errorMessage`, `start`, `complete`, `duration`,
and task counts.

## 3. Find failed or incomplete tasks

```text
platform_list_workflow_tasks(workflow_id=<id>, workspace_id=<id>, status="FAILED")
```

Without a status filter, list all tasks and keep `status != "SUCCEEDED"`.

## 4. Inspect each failed task

```text
platform_get_workflow_task(workflow_id=<id>, task_id=<id>, workspace_id=<id>)
platform_get_workflow_task_log(workflow_id=<id>, task_id=<id>, workspace_id=<id>)
```

Check `exitStatus`, `stderr`, `stdout`, `process`, `tag`, `cpus`, `memory`,
`realtime`, `pcpu`, `pmem`, `rchar`, and `wchar`.

## 5. Read workflow-level logs when task logs are insufficient

```text
platform_get_workflow_log(workflow_id=<id>, workspace_id=<id>)
```

Essential for failures before task execution: script compilation, config
validation, malformed sample sheets, credentials, plugin downloads, channel
errors, and staging.
