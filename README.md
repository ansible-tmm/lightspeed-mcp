# Red Hat Lightspeed MCP — Cursor Setup

Quick guide to connect [Red Hat Lightspeed MCP](https://github.com/RedHatInsights/insights-mcp) to Cursor IDE.

## Prerequisites

- **Podman** installed (verify with `which podman`)
- **Service account** credentials from [console.redhat.com](https://console.redhat.com) → Settings → Service Accounts
- `LIGHTSPEED_CLIENT_ID` and `LIGHTSPEED_CLIENT_SECRET` exported in your shell (e.g. via oh-my-zsh `.zshrc` or `.zshenv`)

### Required Roles by Toolset

| Toolset | Required Role(s) |
|---|---|
| Advisor | `RHEL Advisor viewer` |
| Inventory | `Inventory Hosts viewer` |
| Vulnerability | `Vulnerability viewer`, `Inventory Hosts viewer` |
| Remediation | `Remediations user` |

Assign roles via **Settings → User Access → Groups** on console.redhat.com. See the [upstream docs](https://developers.redhat.com/articles/2025/12/01/how-set-red-hat-lightspeed-model-context-protocol#set_up_credentials) for step-by-step instructions.

## Cursor Configuration

The MCP server entry lives in `~/.cursor/mcp.json`. The following STDIO config uses Podman to run the container and reads credentials from your shell environment:

```json
{
  "mcpServers": {
    "lightspeed-mcp": {
      "type": "stdio",
      "command": "/opt/podman/bin/podman",
      "args": [
        "run",
        "--env", "LIGHTSPEED_CLIENT_ID",
        "--env", "LIGHTSPEED_CLIENT_SECRET",
        "--interactive",
        "--rm",
        "ghcr.io/redhatinsights/red-hat-lightspeed-mcp:latest"
      ],
      "env": {
        "LIGHTSPEED_CLIENT_ID": "${env:LIGHTSPEED_CLIENT_ID}",
        "LIGHTSPEED_CLIENT_SECRET": "${env:LIGHTSPEED_CLIENT_SECRET}"
      }
    }
  }
}
```

> **macOS note:** Podman's path varies by install method. Use `which podman` to find yours (common paths: `/opt/podman/bin/podman`, `/opt/homebrew/bin/podman`, `/usr/local/bin/podman`) and update the `command` field accordingly.

## Verify It Works

1. Open Cursor and go to **Settings → MCP** (or `Cmd+Shift+P` → "MCP: List Servers").
2. You should see `lightspeed-mcp` listed. Click the refresh icon if it doesn't connect automatically.
3. In Agent mode, try a prompt like:

   > "Please explain red-hat-lightspeed-mcp and what I can do with it?"

   or

   > "What systems in my inventory are affected by CVE-2024-1234?"

## Troubleshooting

### "Some tools have naming issues and may be filtered out"

This happens when the MCP server name is too long (>60 chars when combined with tool names). Keep the server key short — `lightspeed-mcp` works fine.

### Container won't start

```bash
# Test the container manually
/opt/podman/bin/podman run --env LIGHTSPEED_CLIENT_ID --env LIGHTSPEED_CLIENT_SECRET --interactive --rm ghcr.io/redhatinsights/red-hat-lightspeed-mcp:latest
```

If you get auth errors, verify your credentials: `echo $LIGHTSPEED_CLIENT_ID` should print your client ID.

### Podman machine not running (macOS)

```bash
podman machine start
```

## Alternative: Streamable HTTP Transport

If you prefer running the server as a persistent process instead of STDIO:

```bash
# Start the server
/opt/podman/bin/podman run --net host --rm \
  ghcr.io/redhatinsights/red-hat-lightspeed-mcp:latest http
```

Then use this config in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "lightspeed-mcp": {
      "type": "http",
      "url": "http://localhost:8000/mcp",
      "headers": {
        "lightspeed-client-id": "${env:LIGHTSPEED_CLIENT_ID}",
        "lightspeed-client-secret": "${env:LIGHTSPEED_CLIENT_SECRET}"
      }
    }
  }
}
```

## References

- [Upstream repo](https://github.com/RedHatInsights/insights-mcp)
- [Setup guide](https://developers.redhat.com/articles/2025/12/01/how-set-red-hat-lightspeed-model-context-protocol)
- [Available toolsets](https://github.com/RedHatInsights/insights-mcp/blob/main/toolsets.md)
