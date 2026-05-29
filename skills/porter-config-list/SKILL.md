---
name: porter-config-list
description: >
  Check Porter CLI configuration and auth status. Triggers on: "porter config",
  "check porter auth", "am I logged in to porter", "porter status", "what cluster am I on",
  "what project am I on", or any request to verify Porter CLI setup.
version: 1.0.0
---

# Porter Config List

Run `porter config list` and show the result. That's it.

```bash
porter config list
```

If the output shows no project/cluster configured, tell the user to run `! porter auth login`.
