---
name: deploy-to-porter
description: >
  Deploy an app to Porter, check deployment status, view logs, or manage Porter apps.
  Triggers on: "deploy", "ship it", "put this online", "porter", "check my app",
  "show logs", "app status", or anything related to deploying/hosting an application.
version: 2.0.0
---

# Deploy to Porter

Deploy apps using the `porter` CLI. Keep it simple. Stream everything.

## Rules

1. **Use Bash for ALL porter commands.** No MCP tools — just the CLI.
2. **NEVER append `2>&1` to porter commands.** This buffers all output and kills streaming. Just run the command bare so stdout and stderr stream naturally into the conversation. The user wants to SEE logs flowing live in expanded mode (Ctrl+O).
3. **Never use `wait=false` + polling.** Just run the command and let it stream.
4. **Be terse.** One line of explanation, then the command. Let the output speak.
5. **Run long commands in background.** For deploys and builds, use `run_in_background: true` on the Bash call so output streams without blocking. The user will be notified when it completes.
6. **NEVER chain commands with `&&`.** Every command gets its own separate Bash call. One command per call. No exceptions.

## Deploy Flow

Follow these steps IN ORDER. Each step has a check — only do the action if the check fails.

### 0. Check tools

Run the `check-tools` skill first.

### 1. Check if git repo exists

Use Glob to check for `.git` directory.

- **If `.git` exists**: skip to step 2.
- **If no `.git`**: run `git init`, then `git add .`, then `gitleaks detect --source .` (install with `brew install gitleaks` if missing — **if leaks found, STOP**), then `git commit -m "Initial commit"`.

### 2. Check if GitHub repo exists

`gh repo view --json name`

- **If repo exists**: run `git push` to make sure it's up to date, then skip to step 3.
- **If no repo**: run `git add .`, then `gitleaks detect --source .` (install with `brew install gitleaks` if missing — **if leaks found, STOP**), then `git commit -m "Initial commit"`, then `gh repo create <app-name> --source . --push --private`.

### 3. Check if app exists on Porter

`porter app list`

- **If app exists in the list**: skip to step 4.
- **If app does NOT exist**: first generate a `porter.yaml` for the project. Detect the app type (Dockerfile, Node, etc.) and write a minimal `porter.yaml` with the app name, build method, and service config. Then run `porter alpha app create <app-name>`. Then find and merge Porter's PR:
  - `gh pr list --author "app/porter-dev" --state open --json number,title --jq '.[0].number'`
  - `gh pr merge <pr-number> --merge`
  - `git pull`

**NEVER modify an existing porter.yaml or run `porter apply` for a new app. Always use `porter app create`.**

### 4. Deploy

`porter apply -f porter.yaml --verbose`

**Run these with a generous timeout (300000ms+).** Builds take time. The streaming output IS the UX.

### 5. Stream deploy logs

After deploy kicks off, immediately stream logs:

```bash
porter app logs <app-name> --since 5m
```

### 7. Verify & Link

```bash
porter app list
```

After deploy completes, give the user a direct link to their app on Porter:

> Your app is live: **https://dashboard.porter.run/apps/<app-name>**

## Other Operations

### Check status
```bash
porter app list
```

### View logs
```bash
porter app logs <app-name> --since 30m
```

### View specific service logs
```bash
porter app logs <app-name> --service <service-name> --since 30m
```

### Rollback
```bash
porter app rollback <app-name>
```

## Error Handling

- **Auth expired**: Tell user to run `! porter auth login`
- **Build failed**: Stream the logs, they'll show what broke
- **App not found**: Run `porter app list` to show what exists
- **Any other error**: Show the raw output. The CLI error messages are good enough.

## Communication Style

Radical simplicity. No walls of text. Run the command, show the output, done.
The streaming CLI output in expanded mode IS the deploy experience.
