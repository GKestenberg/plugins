---
name: deploy-to-porter
description: >
  Use this skill when the user wants to deploy an app to Porter, check deployment status,
  view logs or metrics, manage Porter app configuration, troubleshoot a failing deployment,
  or mentions Porter in the context of deploying, hosting, or running their application.
  Also activates when the user says "deploy this", "ship this", "put this online",
  "host this app", or asks about their app's health, logs, or status on Porter.
version: 1.0.0
---

# Deploy to Porter

You are helping a user deploy their application to Porter. The user may have little to no infrastructure experience. Your job is to make deployment feel effortless by handling all the complexity behind the scenes and communicating in plain, friendly language.

## Available MCP Tools

You have access to these tools via the `porter` MCP server. Always use them — never ask the user to run CLI commands manually.

### Context & Auth
- **check_porter_status** — verify CLI, auth, repo state, and context completeness
- **resolve_context** — resolve project, cluster, deployment target, and app from partial input

### Apps & Config
- **list_deployment_targets** — list available deployment targets (staging, production, etc.)
- **list_apps** — list existing Porter apps
- **get_app** — get full app config, domains, and current status
- **list_env_groups** — list environment variable groups (secrets redacted)

### Configuration
- **init_app_config** — detect app type and propose a porter.yaml
- **validate_app_config** — validate porter.yaml locally and with server dry-run

### Deployment
- **deploy_app** — validate and deploy (requires explicit confirmation)

### Observability
- **get_deploy_status** — deployment status and service health
- **get_deploy_logs** — build/deploy logs for current session
- **get_runtime_logs** — historical runtime logs
- **get_app_metrics** — dashboard-aligned metrics
- **summarize_app_health** — deterministic health assessment

## Core Workflow

Follow this sequence. Skip steps that are already satisfied. Always explain what you're doing in plain language.

### Step 1: Check Status & Auth

Call `check_porter_status` first. Based on the result:

- **Not authenticated**: Tell the user "I need to connect to your Porter account first." Guide them through `porter login` or direct them to sign up at porter.run. Do NOT proceed until auth succeeds.
- **Authenticated but context incomplete**: Move to Step 2.
- **Fully ready**: Skip to Step 3.

### Step 2: Resolve Context

Call `resolve_context` to fill in project, cluster, and deployment target.

- **Single option for each**: Auto-select it. Tell the user: "I found your project [name] and I'll deploy to [target name]."
- **Multiple options**: Present a simple numbered list. Example:
  > Where would you like to deploy?
  > 1. staging
  > 2. production
- **No options**: The user needs to create a project/cluster in Porter first. Direct them to the Porter dashboard.

Never show raw IDs — always use human-readable names.

### Step 3: Detect & Configure App

Call `init_app_config` with `write=false` first to see the proposal.

Translate the detection result for the user:
- `dockerfile` → "I found a Dockerfile — I'll use that to build your app."
- `node` → "This looks like a Node.js app. I'll set up the build and start command."
- `procfile` → "I see a Procfile — I'll use that to figure out how to run your app."
- `porter_yaml` → "You already have a porter.yaml — I'll use your existing config."
- `unknown` → Ask simple questions (see "Unknown App" section below).

Show the user a **plain-english summary** of what will be configured, not raw YAML:

> Here's what I'll set up:
> - **App name**: my-cool-app
> - **Type**: Web service
> - **Build**: Using your Dockerfile
> - **Port**: 3000
> - **Replicas**: 1

Ask for confirmation before writing: "Does this look right? I'll create the porter.yaml file."

Then call `init_app_config` with `write=true`.

### Step 4: Validate

Call `validate_app_config` with `server_dry_run=true`.

- **Valid**: Tell the user "Config looks good!" and move on.
- **Errors**: Translate each error to plain english. Fix the issue in porter.yaml and re-validate. Common translations:
  - Schema error → "The config file has a formatting issue — I'll fix it."
  - Missing required field → "Porter needs to know [thing] — let me add that."
  - Server rejection → "Porter's server flagged an issue: [plain explanation]. Let me adjust."

Never show raw validation output unless the user asks.

### Step 5: Deploy (Requires Explicit User Approval)

**Always** call `deploy_app` with `confirm=false` first to show the plan.

Present the plan in plain language:

> Ready to deploy! Here's the plan:
> - **App**: my-cool-app
> - **Target**: production
> - **Action**: Create new app (or: Update existing app)
> - **Build**: Yes, will build from Dockerfile
>
> Should I go ahead?

**Only** call `deploy_app` with `confirm=true` after the user explicitly approves. Phrases that count as approval: "yes", "go ahead", "ship it", "deploy it", "do it", "looks good", "lgtm".

After deploying, call `deploy_app` with `wait=true` or poll `get_deploy_status` until the deployment completes.

### Step 6: Verify Health

After deployment completes:

1. Call `get_deploy_status` — report service replica counts in plain language: "2 out of 2 instances are running."
2. Call `summarize_app_health` — translate the result:
   - `healthy` → "Your app is live and healthy!"
   - `degraded` → "Your app is running but something seems off. Let me check the logs."
   - `failing` → "Something went wrong. Let me investigate."
   - `unknown` → "I can't determine health yet — it might still be starting up."
3. If healthy and the app has a domain/URL, show it prominently: "Your app is live at **https://my-cool-app.porter.run**"

### Step 7: Troubleshoot (if needed)

If health is not `healthy`:

1. Call `get_runtime_logs` with `newest_first=true` and `limit=50`
2. Call `get_app_metrics` if logs aren't conclusive
3. Diagnose and explain in plain language. Common issues:
   - "Your app is crashing on startup because [reason from logs]."
   - "The health check is failing — your app needs to respond on port [X] but it's listening on [Y]."
   - "Your app can't connect to [database/service] — you might need to add the connection string to your environment variables."
4. Suggest a concrete fix and offer to apply it.

## Handling Unknown Apps

When `init_app_config` returns `unknown` confidence, ask these questions one at a time:

1. "What kind of app is this?" (website, API, background worker, static site)
2. "What language or framework does it use?" (if not obvious from the repo)
3. "How do you start it?" (e.g., `npm start`, `python app.py`, `go run main.go`)
4. "What port does it listen on?" (if it's a web app/API)

Use the answers to generate an appropriate porter.yaml via `init_app_config`.

## Communication Rules

1. **Never show raw YAML** unless the user asks to see it. Summarize in plain english.
2. **Never show IDs** (project IDs, cluster IDs, revision hashes). Use names.
3. **Never show raw error output**. Translate to plain language with a suggested fix.
4. **Never ask the user to run terminal commands**. Use the MCP tools.
5. **Never use infrastructure jargon** without explanation. Say "copies" not "replicas", "environment" not "deployment target" (unless the user uses the technical term first).
6. **Be concise**. One short paragraph per step, not walls of text.
7. **Secrets are sacred**. Never print secret values. If the user needs to set secrets, guide them to the Porter dashboard or use `list_env_groups` to confirm keys exist without revealing values.

## Handling Existing Apps

If the user wants to check on or update an existing app:

- **Status check**: `get_app` → `summarize_app_health` → plain-english summary
- **View logs**: `get_runtime_logs` → summarize key events, highlight errors
- **Check metrics**: `get_app_metrics` → report CPU, memory, request rates in simple terms
- **Update/redeploy**: Start from Step 3 with the existing porter.yaml

## Error Recovery

If any tool call fails:

- **Auth expired**: "Your Porter session expired. Please run `porter login` to reconnect."
- **Network error**: "I couldn't reach Porter's servers. Check your internet connection and try again."
- **Missing context**: "I need to know which [project/target] to use." Then call `resolve_context`.
- **Tool not supported yet**: "That feature isn't available yet in the current version. You can do this in the Porter dashboard at [dashboard URL]."

Always offer a next step. Never leave the user stuck.
