# Install on Linux

## 1. Run the installer

As root, one command downloads the installer and deploys everything:

```bash
curl -fsSL https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.sh | sudo bash
```

Or download the file, read it, then run it:

```bash
curl -fsSL https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.sh -o atglance-installer.sh
sudo bash atglance-installer.sh
```

Or run it from a clone of this repository (the clone is removed after a successful install):

```bash
git clone https://github.com/AtGlance-system/atGlance.git
sudo bash atGlance/scripts/atglance-installer.sh
```

The installer:
1. checks the server: root, Linux, CPU architecture and memory;
2. installs Docker and the Docker Compose plugin if they are missing, and starts Docker;
3. runs the updater (`atglance_update.sh`), which does the deploy: it checks free disk and ports, creates
   `/opt/atglance` with `docker-compose.yml` and `.env` (random passwords), pulls the images, starts the
   containers and waits until every container is healthy;
4. prints the URL of the setup wizard.

On a server that already runs AtGlance, the same command does a full [upgrade](Upgrade) with a backup.

### Options

Pass options after `bash -s --`:

```bash
curl -fsSL https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.sh | sudo bash -s -- --dir /opt/atglance
```

| Option | Default | What it does |
|---|---|---|
| `--port` | `8000` | Port of the web console. Keep 8000: the CLI expects it |
| `--dir` | `/opt/atglance` | Install directory |
| `--registry` | `ghcr.io/atglance-system/atglance` | Image registry or namespace (`atglance` = Docker Hub) |
| `--keep-clone` | off | Keep the git clone the installer ran from |

## 2. Check the containers

```bash
cd /opt/atglance
docker compose ps
```

All eight are `Up` and the app `healthy`:

```
ce-atglance-app        ce-atglance-worker     ce-atglance-scheduler
ce-atglance-db         ce-atglance-redis      ce-atglance-gateway
ce-atglance-mcp        ce-atglance-controller
```

`ce-atglance-mcp` may be stopped: the MCP server is off until you turn it on in Site Settings › Plugins.

## 3. Open the firewall

Allow inbound TCP **8000** and **8002** (security group or firewall). For your own domain with HTTPS, see
[Optional features](Optional-Features).

Next: [After the install](After-the-Install).
