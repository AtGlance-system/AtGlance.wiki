# AtGlance Management Console

Welcome to the wiki of the **AtGlance Management Console** (Community Edition) deployment repository.
The console is a self-hosted web application for your servers: registered systems, service health,
configuration backups and restore, workspaces, users and API keys. The `atglance` CLI on each server reports
to it.

This repository holds only what you need to **install** and **upgrade** the console: Docker Compose files,
installer and updater scripts for Linux and Windows, and guides. The console runs from container images:

| Image | Registry |
|---|---|
| `ghcr.io/atglance-system/atglance/ce-atglance-app` | GitHub Container Registry, tag `latest` |
| `ghcr.io/atglance-system/atglance/ce-atglance-gateway` | GitHub Container Registry, tag `latest` |
| `ghcr.io/atglance-system/atglance/ce-atglance-mcp` | GitHub Container Registry, tag `latest` |

The same images are on Docker Hub as `atglance/ce-atglance-*`. Current release: **2.4.0**.

## Start here

1. Check the [Requirements](Requirements).
2. Install: [on Linux](Install-on-Linux) or [on Windows](Install-on-Windows), or [by hand with Docker Compose](Manual-Install).
3. [After the install](After-the-Install): setup wizard, licence, app key.
4. [Connect your servers](Connect-Servers) with the `atglance` CLI.

## Keep it running

- [Upgrade](Upgrade) to a new release, and [roll back](Rollback) if a check fails.
- [Back up and restore](Backup-and-Restore).
- [Manage and uninstall](Manage-and-Uninstall): status, logs, restart, stop.
- [Images and registries](Images-and-Registries): GHCR or Docker Hub.
- [Optional features](Optional-Features): your own domain with HTTPS, NFS Storage, Azure Storage, MCP server.
- [Configuration](Configuration): every `.env` setting.
- [Troubleshooting](Troubleshooting) and [FAQ](FAQ).

## Quick install

```bash
curl -fsSL https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.sh | sudo bash
```

```powershell
irm https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.ps1 | iex
```
