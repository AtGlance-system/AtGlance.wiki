# Requirements

## Linux

| | Minimum |
|---|---|
| OS | Ubuntu 20.04+, Debian 11+, RHEL / Rocky / Alma 8+, Amazon Linux 2023, Fedora |
| CPU | 2 vCPU, amd64 (arm64 images are not published yet) |
| Memory | 2 GB (1 GB works for small installs) |
| Disk | 5 GB free, more for stored configuration files |
| Access | root or sudo; outbound internet to ghcr.io and GitHub |
| Docker | Not needed beforehand: the installer installs Docker and the Compose plugin (2.23 or newer) |

> **From 4.0.0** the installer refuses a host with less than 2 GB of RAM (below 1800 MB reported) and an arm64
> host; 3.0.0 only warned. See [What's new in 4.0.0](Release-4.0.0).

## Windows

| | Minimum |
|---|---|
| OS | Windows 10/11 (64-bit) or Windows Server 2019+ |
| CPU | 2 vCPU, amd64 |
| Memory | 2 GB free for Docker |
| Disk | 5 GB free |
| Software | Docker Desktop in **Linux containers** mode (the default). The installer tries `winget install Docker.DockerDesktop` if it is missing |
| Access | An elevated PowerShell (Run as administrator); outbound internet to ghcr.io and GitHub |

## Ports

| Port | Who needs it |
|---|---|
| **8000** | The web console, for users and servers (the built-in Caddy proxy; it refuses request bodies over 12 MB) |
| **8002** | The API gateway (Kong): the `atglance` CLI on your servers, and AI clients of the MCP server (`/mcp`) |
| 80 / 443 | Only with your own domain and HTTPS ([Optional features](Optional-Features)) |

MySQL (23306) and Redis (26379) stay inside the Docker network and are never published. Keep 3306 and 6379
closed on the host.

> The `atglance` CLI sends its API calls to port **8002** and logs out through port **8000** of the same host,
> so both must be reachable from your servers on the same host name.
