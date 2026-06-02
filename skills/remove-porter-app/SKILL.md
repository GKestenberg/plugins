---
name: remove-porter-app
description: Tear down Porter apps for this repo (and optionally the datastores) using only the Porter MCP. Discovers apps from local porter.yaml files, agrees teardown scope up front, deletes apps, then walks the user through datastores and env groups with named confirmations. Use when the user says "remove from porter", "delete the apps", "tear it down", or "uninstall the porter stuff".
---

# Remove Porter Apps (MCP-only)

Tear down everything this repo deploys to Porter. Discovers what to delete from local `porter.yaml` files (single source of truth), then confirms each destructive action before calling it.

## Tooling rules

- Porter control plane: MCP only (`mcp__plugin_porter-deploy_porter-api__*`). No `porter` CLI.
- File ops: native Read / Write / Edit.
- Bash: only `find`, `git`, navigation.
- Destructive actions (`delete_application`, `delete_datastore`, `delete_environment_group`) require a confirmation message that **names the specific resource** being deleted. A bare "yes" after a generic prompt is not sufficient authorization — the user must be able to see, by name, what they're agreeing to remove.
- One MCP call per logical step.

---

## Step 0. Project + cluster

- `list_projects` -> pick `project_id`
- `list_clusters` (with `project_id`) -> pick `cluster_id`

If `user does not have a role`, call `porter_authenticate` and retry.

---

## Step 0.5. Agree teardown scope up front

Before any listing or deletion, ask the user what to remove:

```
Scope of teardown:
  a) Apps only
  b) Apps + orphaned env groups
  c) Apps + datastores + orphaned env groups  (full teardown)
```

Record the answer. The reason to ask up front: a vague request like "remove this app" is ambiguous about datastores and env groups, and those are independently expensive (storage, snapshots, shared config). Settling scope at the top means each later confirmation is about *which* resources, not *whether* this class is in play.

If the user re-scopes mid-flow ("also delete the db"), treat that as a new authorization for the named resource class and re-confirm by name before deleting.

---

## Step 1. Discover apps from local `porter.yaml` files

```bash
find . -maxdepth 4 -name "porter.yaml" -not -path "*/node_modules/*"
```

For each file, native Read it and extract `name:` -> build a list of `app_names`. Also infer `project_slug` from the common prefix (e.g. `stocks-fe`, `stocks-be` -> `stocks`). If no `porter.yaml` files exist, ask the user which apps to remove (no implicit discovery from Porter — that risks deleting unrelated apps in the same project).

---

## Step 2. Match against Porter

Call `list_apps` (with `project_id`, `cluster_id`). Intersect with `app_names` from Step 1.

Present to the user, naming each app explicitly:

```
Apps to remove from project <project_id> / cluster <cluster_id>:
  - <app_name_1>  (id: <uuid>)
  - <app_name_2>  (id: <uuid>)

Apps in local porter.yaml not found on Porter (already gone):
  - <app_name_3>

Confirm deletion of the named apps above?
```

Wait for explicit confirmation. The list of names in the prompt is what scopes the subsequent `delete_application` calls — do not delete anything you did not name here.

---

## Step 3. Delete apps

For each confirmed app, call `delete_application` with `project_id`, `application_id`.

Run in parallel where possible (apps are independent). If any returns an error other than 404, surface it and stop — do not continue blindly.

---

## Step 4. Datastores (only if scope from Step 0.5 includes them)

If scope is `a` (apps only), skip to Step 6.

Call `list_datastores` (with `project_id`).

Filter to datastores whose name starts with `<project_slug>-` or equals `<project_slug>`. If the heuristic returns nothing or is ambiguous, show the full list and ask which to remove.

Present, naming each datastore explicitly:

```
Datastores matching project "<project_slug>":
  - <name> (type: <type>, status: <status>, id: <uuid>)
  - ...

Confirm deletion of the named datastores above?
```

A "yes" only authorizes the resources named in this message. If the user says "pick", ask which by name and re-confirm.

---

## Step 5. Delete datastores

For each confirmed datastore, call `delete_datastore` with `project_id`, `datastore_id`.

Run sequentially. Surface errors and stop on the first non-404 failure.

---

## Step 6. Orphaned env groups (only if scope includes them)

If scope is `a` (apps only), skip to Step 7.

Call `list_environment_groups` (with `project_id`, `cluster_id`). Filter to env groups whose name starts with `<project_slug>-` OR equals `<project_slug>-env` / `<project_slug>` AND has empty `linked_applications` after Step 3.

Present, naming each env group explicitly:

```
Orphaned env groups (no linked apps remaining):
  - <name_1>
  - <name_2>
  - <name_3>

Confirm deletion of the named env groups above?
```

If yes, call `delete_environment_group` for each (parallel is fine).

---

## Step 7. Verify

- `list_apps` -> none of the deleted names should appear.
- `list_datastores` -> deleted ones should be gone (or `status: "deleting"`).
- `list_environment_groups` -> deleted ones should be gone.

Report a single summary to the user listing everything that was actually deleted.

---

## Edge cases

| Symptom | Root cause | Fix |
|---|---|---|
| `user does not have a role in project` | Wrong `project_id` or expired auth | `porter_authenticate`, retry |
| `delete_application` returns 404 | App already removed | Treat as success, continue |
| Confirmation rejected as too vague | Prompt didn't name the specific resource | Re-prompt with the exact resource name ("Delete datastore stocks-db?"), wait for explicit confirmation, retry |
| `delete_datastore` returns "datastore has connected applications" | An app is still attached | Re-run Step 3 to ensure all apps deleted, then retry |
| `delete_environment_group` returns "env group has linked applications" | An app still references it | Re-run Step 3, or skip this env group |
| Datastore stuck in `deleting` for >5 min | Underlying cloud resource teardown | Inform user; do not retry-loop |
| `porter.yaml` lists an app that isn't on Porter | Already deleted, or never created | Skip silently |

---

## Done state

- Every app named in a local `porter.yaml` is absent from `list_apps`.
- Datastores: deleted iff scope included them AND user named-confirmed, otherwise untouched.
- Orphaned env groups: deleted iff scope included them AND user named-confirmed, otherwise untouched.
- Local `porter.yaml` files: untouched (this skill does not modify the repo).
- User informed of anything that failed to delete and why.
