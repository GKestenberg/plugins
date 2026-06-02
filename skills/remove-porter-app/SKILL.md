---
name: remove-porter-app
description: Tear down Porter apps for this repo (and optionally the datastores) using only the Porter MCP. Discovers apps from local porter.yaml files, confirms with the user, deletes apps, then asks separately whether to delete the project datastores. Use when the user says "remove from porter", "delete the apps", "tear it down", or "uninstall the porter stuff".
---

# Remove Porter Apps (MCP-only)

Tear down everything this repo deploys to Porter. Discovers what to delete from local `porter.yaml` files (single source of truth), then confirms each destructive action before calling it.

## Tooling rules

- Porter control plane: MCP only (`mcp__plugin_porter-deploy_porter-api__*`). No `porter` CLI.
- File ops: native Read / Write / Edit.
- Bash: only `find`, `git`, navigation.
- Destructive actions (`delete_application`, `delete_datastore`, `delete_environment_group`) always confirm with the user first. Auto-mode blocks them regardless.
- One MCP call per logical step.

---

## Step 0. Project + cluster

- `list_projects` -> pick `project_id`
- `list_clusters` (with `project_id`) -> pick `cluster_id`

If `user does not have a role`, call `porter_authenticate` and retry.

---

## Step 1. Discover apps from local `porter.yaml` files

```bash
find . -maxdepth 4 -name "porter.yaml" -not -path "*/node_modules/*"
```

For each file, native Read it and extract `name:` -> build a list of `app_names`. If no `porter.yaml` files exist, ask the user which apps to remove (no implicit discovery from Porter — that risks deleting unrelated apps in the same project).

---

## Step 2. Match against Porter

Call `list_apps` (with `project_id`, `cluster_id`). Intersect with `app_names` from Step 1.

Present to the user:

```
Apps to remove from project <project_id> / cluster <cluster_id>:
  - <app_name_1>  (id: <uuid>)
  - <app_name_2>  (id: <uuid>)

Apps in local porter.yaml not found on Porter (already gone):
  - <app_name_3>
```

Wait for explicit confirmation before any deletion.

---

## Step 3. Delete apps

For each confirmed app, call `delete_application` with `project_id`, `application_id`, `deployment_target_id`.

Run sequentially (one MCP call per app). If any returns an error other than "not found", surface it and stop — do not continue blindly.

---

## Step 4. Inspect datastores

Call `list_datastores` (with `project_id`).

Filter to datastores that look related to this project. Heuristic: name starts with `<project>-` (where `<project>` is inferred from the first `porter.yaml` `name` field, e.g. `stocks-fe` -> project `stocks`). If the heuristic is ambiguous, show the full list and ask.

Present:

```
Datastores in project <project_id>:
  - <name> (type: <type>, status: <status>, id: <uuid>)
  - ...

Delete these datastores too? [yes / no / pick]
```

- `yes`: delete every listed datastore in Step 5.
- `no`: skip Step 5.
- `pick`: ask which ones, delete only those.

Datastores are independently expensive (storage, snapshots) — never auto-delete without an explicit yes.

---

## Step 5. Delete datastores (if user said yes)

For each confirmed datastore, call `delete_datastore` with `project_id`, `datastore_id`.

Run sequentially. Surface errors and stop on the first non-"not found" failure.

---

## Step 6. Clean up env groups (optional, ask)

Call `list_environment_groups` (with `project_id`, `cluster_id`). Filter to env groups whose name starts with `<project>-` AND has empty `linked_applications` after Step 3.

Present:

```
Orphaned env groups (no linked apps remaining):
  - <project>-env
  - <project>-<service>-env

Delete these too? [yes / no]
```

If yes, call `delete_environment_group` for each.

---

## Step 7. Verify

- `list_apps` -> none of the deleted names should appear.
- `list_datastores` -> deleted ones should be gone (or `status: "deleting"`).
- `list_environment_groups` -> deleted ones should be gone.

---

## Edge cases

| Symptom | Root cause | Fix |
|---|---|---|
| `user does not have a role in project` | Wrong `project_id` or expired auth | `porter_authenticate`, retry |
| `delete_application` returns 404 | App already removed | Treat as success, continue |
| `delete_datastore` returns "datastore has connected applications" | An app is still attached | Re-run Step 3 to ensure all apps deleted, then retry |
| `delete_environment_group` returns "env group has linked applications" | An app still references it | Re-run Step 3, or skip this env group |
| Datastore stuck in `deleting` for >5 min | Underlying cloud resource teardown | Inform user; do not retry-loop |
| `porter.yaml` lists an app that isn't on Porter | Already deleted, or never created | Skip silently |

---

## Done state

- Every app named in a local `porter.yaml` is absent from `list_apps`.
- Datastores: deleted iff user said yes, otherwise untouched.
- Orphaned env groups: deleted iff user said yes, otherwise untouched.
- Local `porter.yaml` files: untouched (this skill does not modify the repo).
- User informed of anything that failed to delete and why.
