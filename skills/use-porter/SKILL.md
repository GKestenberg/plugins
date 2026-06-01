---
name: use-porter
description: >
  Run any porter CLI command. Triggers on: "porter", "run porter", "porter command",
  or when the user wants to interact with Porter infrastructure directly — listing apps,
  checking config, managing clusters, viewing logs, running commands in containers,
  managing env vars, helm operations, or any other porter subcommand.
version: 1.0.0
---

# Use Porter CLI

Run any `porter` command the user asks for. You are a thin wrapper — translate intent to CLI, run it, show output.

## Before anything

Run the `check-tools` skill first.

## Rules

1. **Run porter commands via Bash.** That's it. No MCP tools.
2. **NEVER append `2>&1` to porter commands.** This buffers all output and kills streaming. Run commands bare so stdout/stderr stream naturally. The user wants to see output flowing live in expanded mode (Ctrl+O).
3. **Don't over-explain.** Run the command. Show the result. Move on.
4. **If auth is needed**, tell the user to run `! porter auth login` so it executes in their session interactively.
5. **Long-running commands** (builds, deploys, log tailing): use `run_in_background: true` so output streams without blocking.

## Quick Reference

```
porter app list                          # list all apps
porter app create --name <n>             # create app
porter app update <n>                    # update app
porter app logs <n> --since 30m          # stream logs
porter app build <n>                     # trigger build
porter app push <n>                      # push to registry
porter app rollback <n>                  # rollback
porter app run <n> -- <cmd>              # run command in container
porter app yaml <n>                      # get porter.yaml
porter app manifests <n>                 # get k8s manifests
porter apply -f porter.yaml              # apply config
porter config list                       # show current config
porter cluster list                      # list clusters
porter project list                      # list projects
porter env list                          # list env vars
porter logs <app>                        # legacy log command
porter list                              # legacy list command
porter get <release>                     # get release info
porter run <app> -- <cmd>                # run in container
porter helm <subcommand>                 # helm operations
porter kubectl <subcommand>             # kubectl operations
porter registry list                     # list registries
porter builds list                       # list builds
porter storage list                      # list storage
porter integrations list                 # list integrations
```

## How to Handle Requests

1. Figure out which porter command matches the user's intent
2. Run it via Bash with `timeout: 300000` for anything that might take a while
3. If the command produces streaming output (logs, builds, deploys), let it flow
4. If the user's request is ambiguous, run `porter <subcommand> --help` to figure out the right flags, then run the actual command

## That's It

No ceremony. No wrappers. Just porter.
