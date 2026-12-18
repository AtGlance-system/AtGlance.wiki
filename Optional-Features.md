# Optional features

## Your own domain with HTTPS

The app container has a built-in Caddy proxy. Set up the domain and HTTPS mode in the console after the
install, then add the overlay, which publishes ports 80 and 443:

```bash
sudo docker compose -f docker-compose.yml -f docker-compose.domain.yml up -d
```

Full guide: [docs/custom-domain.md](https://github.com/AtGlance-system/atGlance/blob/main/docs/custom-domain.md). Any other reverse proxy
(nginx, Traefik, a cloud load balancer) in front of port 8000 works too.

## NFS Storage (premium)

Keep configuration files and backups on NFS exports. The controller mounts the exports in use into the
console containers; it needs the overlay:

```bash
sudo docker compose -f docker-compose.yml -f docker-compose.nfs.yml up -d
```

Guide: [docs/NFS_STORAGE.md](https://github.com/AtGlance-system/atGlance/blob/main/docs/NFS_STORAGE.md).

## Azure Storage (premium)

Configuration files and backups in Azure Blob Storage. No overlay: turn it on in Site Settings › Plugins with
a licence that includes it. Guide: [docs/AZURE_STORAGE.md](https://github.com/AtGlance-system/atGlance/blob/main/docs/AZURE_STORAGE.md).

## Agent Monitoring (premium)

Live monitoring of the servers that run the `atglance` 3.x agent: health, CPU, memory, disk, network,
services, application checks, alerts and notifications, on **Servers** in the top bar. The agent keeps one
outbound WebSocket connection; no inbound port opens on the server. Set `ATGLANCE_AGENT_GATEWAY_SECRET` and
`TSDB_PASSWORD` in `.env`, then:

```bash
sudo docker compose -f docker-compose.yml -f docker-compose.agents.yml up -d
```

Guide: [docs/AGENT_MONITORING.md](https://github.com/AtGlance-system/atGlance/blob/main/docs/AGENT_MONITORING.md).

## Remote Tunnel (premium)

Audited access to servers on private networks: browser terminal, file transfer, web page and TCP port
forwarding, through direct routes, SSH bastions and proxies, Agent Tunnel connectors or a reverse tunnel.
Nothing to set in `.env`:

```bash
sudo docker compose -f docker-compose.yml -f docker-compose.tunnel.yml up -d
# with Agent Tunnel connectors (publishes TUNNEL_PORT, 8443)
sudo docker compose -f docker-compose.yml -f docker-compose.tunnel.yml -f docker-compose.tunnel-connectors.yml up -d
```

Guide: [docs/REMOTE_TUNNEL.md](https://github.com/AtGlance-system/atGlance/blob/main/docs/REMOTE_TUNNEL.md).

## Google Drive backups

Copies of the Database and Configuration & console files backups in your own Google Drive, with your own
Google OAuth client. No overlay. Guide: [docs/GOOGLE_DRIVE.md](https://github.com/AtGlance-system/atGlance/blob/main/docs/GOOGLE_DRIVE.md).

## MCP server

AI tools (Claude, VS Code, GitHub Copilot, n8n) reach the console at `<host>:8002/mcp` through the gateway, each
with its own API key. It is off by default: Site Settings › Plugins › MCP Server.

## Combine overlays

```bash
sudo docker compose -f docker-compose.yml -f docker-compose.domain.yml -f docker-compose.agents.yml -f docker-compose.tunnel.yml up -d
```

The updater keeps the overlays a console was started with.
