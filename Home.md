# AtGlance Management Console

Welcome to the wiki of the **AtGlance Management Console** (Community Edition) deployment repository.
The console is a self-hosted web application for your servers: registered systems, service health,
configuration backups and restore, workspaces, users and API keys. The `atglance` CLI on each server reports
to it.

This repository holds only what you need to **install** and **upgrade** the console: Docker Compose files,
installer and updater scripts for Linux and Windows, and guides. The console runs from container images:

| Image | What it runs |
|---|---|
| `atglance/ce-atglance-app` | Console, API, worker, scheduler, controller (and the optional services' app roles) |
| `atglance/ce-atglance-gateway` | API gateway (Kong) |
| `atglance/ce-atglance-mcp` | MCP server |
| `atglance/ce-atglance-agent-gateway` | Agent gateway (Agent Monitoring, optional) |
| `atglance/ce-atglance-tunnel` | Tunnel service (Remote Tunnel, optional) |

Images are on Docker Hub (the default) and as `ghcr.io/atglance-system/atglance/ce-atglance-*` on the GitHub
Container Registry, tags `latest` and the release number. Current release: **3.0.0**, with the `atglance` CLI
**3.1.0**. See [Images and registries](Images-and-Registries).

**Next: 4.0.0** (pre-release, not released yet): Cloud Connect, Ops Tools, MCP Chat, Claude Code, Kubernetes
and network isolation. See [What's new in 4.0.0](Release-4.0.0).

## Start here

1. Check the [Requirements](Requirements).
2. Install: [on Linux](Install-on-Linux) or [on Windows](Install-on-Windows), or [by hand with Docker Compose](Manual-Install).
3. [After the install](After-the-Install): setup wizard, licence, app key.
4. [Connect your servers](Connect-Servers) with the `atglance` CLI.

## The atglance CLI

`atglance` runs on each server: service health on its own, and with the console, registration, versioned
config backups, safe restore, a daily check and sync, and (from 3.0) the agent for live monitoring.

- [Overview and features](CLI-Overview): what it does and what the console gives it.
- [Install the CLI](CLI-Install): `.deb`, `.rpm`, `.tar.gz`; upgrade from 1.x; remove.
- [Workflows](CLI-Workflows): connect a server, back up and restore, schedule, scripts.
- [Commands](CLI-Commands): every command and option, health states, exit codes.
- [Agent and monitoring](CLI-Agent): Agent Monitoring on Linux, Windows Server and macOS.
- [CLI troubleshooting](CLI-Troubleshooting): what `atglance check` says and how to fix it.

## Keep it running

- [Upgrade](Upgrade) to a new release, and [roll back](Rollback) if a check fails.
- [Back up and restore](Backup-and-Restore).
- [Manage and uninstall](Manage-and-Uninstall): status, logs, restart, stop.
- [Images and registries](Images-and-Registries): GHCR or Docker Hub.
- [Optional features](Optional-Features): your own domain with HTTPS, NFS Storage, Azure Storage, MCP server.
- [Configuration](Configuration): every `.env` setting.
- [What's new in 4.0.0](Release-4.0.0) (pre-release).
- [Troubleshooting](Troubleshooting) and [FAQ](FAQ).

## Quick install

```bash
curl -fsSL https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.sh | sudo bash
```

```powershell
irm https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.ps1 | iex
```
