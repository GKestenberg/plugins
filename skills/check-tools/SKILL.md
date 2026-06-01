---
name: check-tools
description: >
  Check if required CLI tools are installed and install any that are missing.
  Triggers on: "check tools", "install tools", "setup", "are my tools installed",
  or automatically before any skill that needs porter, gh, gitleaks, or other CLI tools.
version: 1.0.0
---

# Check Tools

Check if required CLI tools are installed. Install any that are missing.

Run each check as a separate `which <tool>` call. If missing, install it.

## Required Tools

| Tool | Check | Install |
|------|-------|---------|
| porter | `which porter` | `brew install porter-dev/porter/porter` |
| gh | `which gh` | `brew install gh` |
| gitleaks | `which gitleaks` | `brew install gitleaks` |

If brew is not available, point the user to:
- porter: https://docs.porter.run/cli/installation
- gh: https://cli.github.com
- gitleaks: https://github.com/gitleaks/gitleaks
