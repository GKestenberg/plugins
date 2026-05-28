# Porter Deploy Plugin for Claude Code

Deploy any app to [Porter](https://porter.run) through natural conversation. No infrastructure experience required.

## What it does

This plugin connects Claude Code to your Porter account via MCP, then guides you through deploying your app with plain-language conversation. It handles:

- **Auto-detection**: Identifies your app type (Dockerfile, Node.js, Procfile, or custom)
- **Configuration**: Generates and validates `porter.yaml` for you
- **Deployment**: Deploys with a confirmation step — nothing happens without your approval
- **Monitoring**: Checks health, shows logs, and diagnoses issues in plain english

## Prerequisites

- A [Porter](https://porter.run) account with at least one project and cluster
- The Porter CLI installed and authenticated (`porter login`)
- [Claude Code](https://claude.ai/code) installed

## Installation

Install from the Claude Code plugin marketplace:

```
/plugin install porter-deploy@claude-plugins-official
```

Or install directly from this repository:

```
/plugin install porter-dev/porter-deploy
```

## Usage

Open Claude Code in your app's repository and say:

```
Help me deploy this app to Porter
```

Claude will walk you through the entire process — detecting your app, configuring it, and deploying it. You'll be asked to confirm before anything is deployed.

### Other things you can ask

- "What's the status of my app on Porter?"
- "Show me the logs for my Porter app"
- "My app is failing, help me fix it"
- "Deploy this to staging"
- "Update my Porter deployment"

## How it works

The plugin provides:

1. **MCP Server** (`.mcp.json`) — Connects Claude to Porter's 15 MCP tools for context resolution, configuration, deployment, and observability
2. **Deploy Skill** (`skills/deploy-to-porter/SKILL.md`) — Teaches Claude how to orchestrate the tools in the right order and communicate results in plain language

## Development

The MCP server is built into the Porter CLI (`porter mcp serve`). The plugin itself is configuration and skill definitions — no additional code to build.

To test locally:

```sh
# Make sure Porter CLI is built and authenticated
porter login

# Add the MCP server manually for testing
claude mcp add porter -- porter mcp serve

# Start Claude Code in your app repo
claude
```

## License

MIT — see [LICENSE](LICENSE).
