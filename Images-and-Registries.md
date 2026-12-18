# Images and registries

| Image | GitHub Container Registry | Docker Hub |
|---|---|---|
| App, worker, scheduler, controller | `ghcr.io/atglance-system/atglance/ce-atglance-app:latest` | `atglance/ce-atglance-app:latest` |
| API gateway (Kong) | `ghcr.io/atglance-system/atglance/ce-atglance-gateway:latest` | `atglance/ce-atglance-gateway:latest` |
| MCP server | `ghcr.io/atglance-system/atglance/ce-atglance-mcp:latest` | `atglance/ce-atglance-mcp:latest` |
| Agent gateway (Agent Monitoring, optional) | `ghcr.io/atglance-system/atglance/ce-atglance-agent-gateway:latest` | `atglance/ce-atglance-agent-gateway:latest` |
| Tunnel service (Remote Tunnel, optional) | `ghcr.io/atglance-system/atglance/ce-atglance-tunnel:latest` | `atglance/ce-atglance-tunnel:latest` |

Both registries hold the same images (same digests). Images are published for `linux/amd64`.

## Which registry is used

- **New installs** use Docker Hub: it is the default in `docker-compose.yml` (`ATGLANCE_REGISTRY=atglance`).
- **Existing installs** keep the registry their containers came from: the updater reads it from the running
  containers.
- Choose one explicitly with `--registry` (Linux) / `-Registry` (Windows), or `ATGLANCE_REGISTRY` in `.env`.

## Move a console to the GitHub Container Registry

```bash
cd /opt/atglance
sudo sed -i 's#^ATGLANCE_REGISTRY=.*#ATGLANCE_REGISTRY=ghcr.io/atglance-system/atglance#' .env || echo 'ATGLANCE_REGISTRY=ghcr.io/atglance-system/atglance' | sudo tee -a .env
curl -fsSL https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance_update.sh | sudo bash -s -- --yes
```

To go back to Docker Hub, set `ATGLANCE_REGISTRY=atglance` the same way.

## Pin a release

`ATGLANCE_VERSION` in `.env` chooses the tag (`latest` by default). The updater always deploys `latest`;
a [rollback](Rollback) sets it to `rollback-<time>` until you set `latest` again.
