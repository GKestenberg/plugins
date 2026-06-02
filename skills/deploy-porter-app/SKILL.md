---
name: deploy-porter-app
description: Deploy one or many services from a repo to Porter using only the Porter MCP. Handles env groups, datastore provisioning, public URL discovery, and rewiring .env.prod with real values. Use when the user says "deploy to porter", "deploy fe/be/everything", or wants to wire up multi-service projects.
---

# Deploy to Porter (MCP-only)

Deploy `1..N` services from one repo. Single-app and multi-app are the same flow; multi-app just iterates Steps 1, 6, 7.

## Tooling rules

- Porter control plane: MCP only (`mcp__plugin_porter-deploy_porter-api__*`). No `porter` CLI.
- File ops: native Read / Write / Edit. No `Bash > file`, no `ctx_execute` for writes.
- Bash: only `git`, `find`, navigation. Never chain with `&&` (harness blocks it).
- Confirm with user before `create_datastore` (auto-mode blocks it regardless).
- Async waits: `ScheduleWakeup` at 180s+. No tight polling loops.
- One MCP call per logical step. Don't pre-batch unrelated calls.

## Naming convention

- App: `<project>-<service>` (e.g. `stocks-fe`, `stocks-be`).
- Datastore: `<project>-db`.
- Project env group: `<project>-env`.
- Per-app env group (optional, only if real per-app overrides exist): `<project>-<service>-env`.

---

## Step 0. Project + cluster

Call:
- `list_projects` -> pick `project_id`
- `list_clusters` (with `project_id`) -> pick `cluster_id`
- `list_deployment_targets` (with `project_id`, `cluster_id`) -> pick `deployment_target_id` (use the `default` one)

If any call returns `user does not have a role`: call `porter_authenticate`, then retry.

Confirm with user only if multiple options exist.

---

## Step 1. Inventory services

```bash
find . -maxdepth 3 -name Dockerfile -not -path "*/node_modules/*"
```

For each result, the service directory is the Dockerfile's parent. Build a list of `{service_name, dir, dockerfile_path, port}`. Infer `port` from `EXPOSE` in the Dockerfile or from `package.json` scripts; ask the user only if neither reveals it.

---

## Step 2. `.env.prod`

| State | Action |
|---|---|
| `.env.prod` exists | Read it, treat as canonical |
| `.env` exists, `.env.prod` does not | Read `.env`, Write contents to `.env.prod` |
| Neither exists | Ask the user what vars the apps need, then Write `.env.prod` |

Ensure `.gitignore` covers (native Edit, idempotent):

```
.env
.env.*
!.env.example
```

Then:

```bash
git ls-files | grep -E '\.env'
```

If any `.env*` file is tracked, stop and ask before `git rm --cached`.

---

## Step 3. Discover existing Porter state

Run in parallel:
- `list_apps` (project, cluster)
- `list_datastores` (project)
- `list_environment_groups` (project, cluster)

Build a set of existing names. In subsequent steps, "create" means create-if-absent and "update" means use the update variant when present.

---

## Step 4. Datastore (only if backend reads `DATABASE_URL`)

If no app references `DATABASE_URL` in `.env.prod`, skip this step entirely.

If `<project>-db` is absent:
1. Tell the user the exact resource shape (type, size, cluster).
2. Wait for explicit confirmation.
3. Call `create_datastore`:

```
project_id, requestBody:
  name: <project>-db
  type: postgres
  kind: in_cluster
  cluster_id: <cluster_id>
  connected_cluster_ids: [<cluster_id>]
  in_cluster_postgres: { cpu_cores: 0.1, ram_megabytes: 256, storage_gb: 1 }
```

Poll via `list_datastores`. Provisioning takes 1-3 min for in-cluster.

When `status == "available"`:
- `get_datastore_credentials` with `reveal: true`
- Stash `endpoints[0].url` as `DATABASE_URL`. Stash `password` as `POSTGRES_PASSWORD`.

---

## Step 5. Create the project-wide env group

Classify each `.env.prod` key:
- `secret` if name matches `/API_KEY|PASSWORD|SECRET|TOKEN|COOKIE_PASSWORD/i`.
- `variable` otherwise.

If `<project>-env` is absent, call `create_environment_group`:

```
project_id, requestBody:
  name: <project>-env
  cluster_id: <cluster_id>
  type: porter
  porter:
    variables: [ {key, value}, ... ]
    secrets:   [ {key, value}, ... ]
```

If present, call `update_environment_group` with `update_mode: save_and_deploy`.

Inject the datastore `DATABASE_URL` from Step 4. Leave any `*_URL` / `*_REDIRECT_URI` values as their current `.env.prod` value for now — Step 7 rewrites them with real Porter URLs.

---

## Step 6. Create each app

For each service from Step 1, if `<project>-<service>` is absent, call `create_application`:

```
project_id, cluster_id, deployment_target_id
requestBody:
  name: <project>-<service>
  build:
    context: ./<service>
    method: docker
    dockerfile: <service>/Dockerfile        # REPO-ROOT relative
  services:
    - name: web
      type: web
      port: <service_port>
      cpu_cores: 0.5
      ram_megabytes: 1024
      instances: 1
  environment_groups:
    - <project>-env
```

If present, call `update_application` with the same shape. If you only need to change resource limits, use `patch_application`.

If `create_application` returns `unable to find latest environment with provided name`, the env group from Step 5 has not propagated yet. Retry the call once.

---

## Step 7. Fetch URLs, rewrite `.env.prod`, push real values

For each app from Step 6:
- `get_application` -> read `services[].domains[].name` -> `<app-public-url>`.

You now have real values for everything. Native Edit `.env.prod` to replace placeholders / localhost:

```
DATABASE_URL=<from Step 4>
POSTGRES_PASSWORD=<from Step 4>
WORKOS_REDIRECT_URI=https://<be-domain>/api/v1/auth/callback
NEXT_PUBLIC_API_BASE_URL=https://<be-domain>/api/v1
NEXT_PUBLIC_FRONTEND_URL=https://<fe-domain>
APP_BASE_URL=https://<fe-domain>
PROJECT_MODE=prod
```

Then push the same values into Porter via `update_environment_group` (`update_mode: save_and_deploy`). Linked apps redeploy automatically.

---

## Step 8. Verify

For each app:
- `get_application_status` -> all services `RUNNING`.
- `list_application_events` (status `["SUCCESS","FAILED"]`) -> latest DEPLOY is `SUCCESS`.
- `list_application_logs` (`since: "5m"`) -> expected boot lines, no crashes.

If any deploy is `PENDING` for more than 5 min, jump to "Edge cases" below.

---

## Step 9. External follow-ups (always surface to user)

- WorkOS / OAuth: add the new `WORKOS_REDIRECT_URI` to the provider's allowed redirects.
- DB migrations: most backends migrate on boot. If not, use `trigger_job_run` or have the user open a local tunnel.
- Rotate any secret that ever lived in a committed `.env.prod`.

---

## Edge cases

| Symptom | Root cause | Fix |
|---|---|---|
| `user does not have a role in project` | Wrong `project_id` or expired auth | `porter_authenticate`, then `list_projects` |
| `unable to find latest environment with provided name` | Env group just created, not propagated | Retry the call once |
| Deploy stuck `PENDING` then `DEPLOYMENT_TIMEOUT` | Cluster out of pod slots | `list_cluster_pods` + `list_node_groups`. Look for `Too many pods` / `max node group size reached`. Bump node group max in Porter dashboard, OR `delete_application` for unused apps |
| Pod OOMKilled at boot | `ram_megabytes` too low (Next.js dev needs >=1024) | `patch_application` to raise, then `redeploy_application` |
| `error opening Dockerfile: ... no such file or directory` | `dockerfile` is context-relative, not repo-root-relative | Use `<service>/Dockerfile` |
| `cannot unmarshal !!map into string` | `environment_groups` written as list-of-maps | Use list of name strings: `["<project>-env"]` |
| Next.js client still shows old `NEXT_PUBLIC_*` after env update | Next bakes `NEXT_PUBLIC_*` at build time | `redeploy_application` (forces fresh build), or pass as Docker build args |
| App-level runtime errors (null deref, 500 from a handler) | App code bug, not infra | Surface to user. Do not patch app code from this skill |

---

## Done state

- `project_id` + `cluster_id` confirmed.
- `<project>-db` `available` (if needed).
- `<project>-env` exists, holds all real values.
- Every service has a healthy `create_application` / `update_application` result.
- `get_application_status` -> `RUNNING` for every app.
- `.env.prod` reflects real Porter URLs and DB creds (via native Edit).
- `.gitignore` covers `.env*` except `.env.example`.
- User told about WorkOS dashboard update and DB migration step.
