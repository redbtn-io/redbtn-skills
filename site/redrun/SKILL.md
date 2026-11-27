---
name: redrun
description: "Use redRun (namespace redrun/default): workspaces and functions, builds, deploys, invokes, schedules, secrets, and nodes. Read this for the rules that break builds when missed: the id parameter, full replace file updates, deep merged env, and verifying a deploy actually shipped. For gateway basics and auth, read the mcp skill first at https://skills.redbtn.io/mcp."
version: 1.0.1
---

# redRun

## What this is

redRun is where code runs on the platform. The namespace is
`redrun/default` on the gateway at `https://mcp.redbtn.io/redrun/default`.

A **workspace** is the unit: either an **app** (a long lived service
with a port, domains, and replicas) or a **function** (invoked on
demand). Workspaces carry source files, config, env vars, and build
settings. Around them sit builds and deployments, schedules, secrets,
projects and environments for grouping, GitHub connections for source,
and the fleet of worker nodes that execute everything.

For gateway basics and auth, read the mcp skill first. This skill
teaches redRun itself, and it leads with the four rules that break
things when missed.

## Rule 1: the parameter is `id`

Every workspace tool takes the workspace identifier as `id`:
`redrun_workspace_get`, `redrun_workspace_update`,
`redrun_workspace_build`, `redrun_workspace_logs`, all of them. There
is no `workspaceId` argument, and passing one errors. The same applies
to builds and schedules on a workspace: find the workspace first with
`redrun_workspace_list` (filter by type, build state, search, or tags),
then use its `id` everywhere.

## Rule 2: a files update is a full replace

`redrun_workspace_update` accepts a `files` map of filename to content.
**That map is the workspace's whole file set after the call, not a
patch.** Any file you leave out is gone. When you update files, send
every file the app needs, including the quiet ones:

- Dotfiles count. A `.npmrc` the Dockerfile copies, a `.gitignore`, an
  env example the build reads: if the build expects it and it is not in
  the map, the build breaks in ways that look unrelated.
- Read the current set first with `redrun_workspace_get` (it includes
  source files by default) and work from that complete list, so an
  update never silently deletes a file you forgot existed.

## Rule 3: env deep merges, files do not

The exception to Rule 2 is env. `appConfig.env` on an update is
**deep merged**: keys you send are set, keys you do not send are left
alone. So env can be updated one key at a time safely. The mirror image
warning: because env merges, deleting a key takes intent. To wipe all
env keys, pass `clearEnv: true`, which exists as a safety guard exactly
so it never happens by accident.

## Rule 4: verify the ship, do not assume it

An update call succeeding means the config was accepted. It does not
mean the new code is running. After any change that should go live:

1. Build with `redrun_workspace_build`. It returns a job id; pass
   `sync: true` to wait for completion instead of guessing.
2. Check the state: `redrun_workspace_get` for the workspace's build
   state, `redrun_workspace_builds_list` and
   `redrun_workspace_build_get` for the build record.
3. When a build fails, read `redrun_workspace_logs` before retrying.
   Retrying a build you have not diagnosed just fails it twice.
4. App workspaces also have lifecycle actions through
   `redrun_workspace_lifecycle` (start, stop, restart, redeploy, scale)
   and `redrun_workspace_reconcile` to re-sync the running container
   and routing to the desired config.

## Invoking functions

`redrun_invoke` calls a deployed function or app endpoint by slug, with
a method, body, and query parameters. Two kinds of callers can invoke:

- A caller holding the platform API key can invoke any function.
- A signed in session can invoke function workspaces that account owns.

Everyone else gets refused, and a function workspace owned by someone
else is not invocable by your session. After invoking, the execution is
inspectable: `redrun_execution_list`, `redrun_execution_get` (with logs
and result), and `redrun_execution_logs`. When an invoke behaves
strangely, read the execution before changing the function.

## Schedules, two kinds

- **Workspace schedules** (`redrun_workspace_schedules_list`,
  `redrun_workspace_schedule_create`, and friends) attach cron or
  webhook triggers to a workspace.
- **Scheduler jobs** (`redrun_scheduler_jobs_list`,
  `redrun_scheduler_job_create`, and friends) are cron jobs for
  functions, named and managed on their own.

Both take cron expressions with a timezone and an enabled flag. A
schedule that exists but is disabled does nothing, which is worth
checking before debugging the function behind it.

## Source from git, secrets, and the fleet

- Git backed workspaces: `redrun_workspace_git_get` reads the source
  configuration and sync status; `redrun_workspace_git_configure` with
  `sync: true` pulls the latest code without reconfiguring;
  `redrun_workspace_git_promote` promotes a branch into the branch the
  workspace deploys, through a pull request with checks.
- GitHub connections: `redrun_github_connections_list` and
  `redrun_github_connection_get` read the account's GitHub connections.
  Connection reads show a token preview only; the webhook secret is never
  returned.
- Secrets: `redrun_secret_list`, `redrun_secret_create`,
  `redrun_secret_get`, `redrun_secret_update`, `redrun_secret_delete`,
  scoped global, per function, or per workspace. Values are redacted by
  default on read. Never put a secret value in a workspace file, a log
  line, or a commit; that is what the secret store is for.
- Nodes: `redrun_nodes_list` and `redrun_node_get` describe the worker
  fleet (capacity, memory, disk). They are admin tools; a refusal there
  is a permissions fact, not an outage.

## Conduct

- `id`, always. Full file set, always. Env merges, files replace.
- Build, then check the build state, then check the running thing.
  Report what the build record says, not what the update call implied.
- Read logs before retrying anything.
- Deleting a workspace deletes its files with it. Confirm the target id
  twice before `redrun_workspace_delete`.
