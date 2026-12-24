# What's new in 4.0.0 (pre-release)

> **Not released yet.** The current release is **3.0.0** (images `latest` and `3.0.0`), with the `atglance` CLI
> **3.1.0**. Nothing on this page is in those images. The 4.0.0 compose files and guides are on the
> [`Version4.0.0-cloud-connect`](https://github.com/AtGlance-system/atGlance/tree/Version4.0.0-cloud-connect)
> branch of the deployment repository until the release. The updater moves a console to 4.0.0 only once it is
> released.

## Management Console 4.0.0

| What | Details |
|---|---|
| **Cloud Connect** (premium) | Read-only Azure, AWS and Google Cloud inventory and costs, in its own container (`docker-compose.cloud.yml`). Onboarding scripts and templates: [`integrations/`](https://github.com/AtGlance-system/atGlance/blob/Version4.0.0-cloud-connect/integrations/README.md) |
| **Ops Tools** | For the super administrator: Database Manager, Logs, API Manager and the Metrics Database, read-only and for a set time (`docker-compose.ops-tools.yml`). Guide: [ops-tools.md](https://github.com/AtGlance-system/atGlance/blob/Version4.0.0-cloud-connect/docs/ops-tools.md) |
| **MCP** | A `/mcp` page with a Chat for all users, MCP settings (what is shared with which role and workspace) and more MCP tools. Guide: [mcp.md](https://github.com/AtGlance-system/atGlance/blob/Version4.0.0-cloud-connect/docs/mcp.md) |
| **Claude Code (headless)** | A new AI Connect provider (`docker-compose.claude-code.yml`, image `atglance/ce-atglance-claude-code`). Guide: [ai-claude-code.md](https://github.com/AtGlance-system/atGlance/blob/Version4.0.0-cloud-connect/docs/ai-claude-code.md) |
| **Kubernetes** | Kustomize manifests and a Helm chart, with autoscaling: [`kubernetes/`](https://github.com/AtGlance-system/atGlance/blob/Version4.0.0-cloud-connect/kubernetes/README.md) |
| **Network isolation** | Four Docker networks. MySQL, Redis and TimescaleDB are on an internal `data` network (no internet) with only the containers that use them; the controller is on `control`; the MCP server is on an internal `mcp` network |
| **Home page** | Signed-out visitors see an example view, the features, "How it works", and Support and Contact cards. A "Skip to main content" link and a show/hide password button on the sign-in form |
| **Names** | Workspaces (was Enterprise Console), Settings (was Site Settings), Cloud Resources in the top bar |
| **Other** | Vulnerability Checks can be stopped (one run at a time), circuit breakers, agent and cloud notifications |
| **Security** | PHP 8.4, API gateway on Kong 3.9.5, Go 1.26.12 for the agent gateway and the tunnel service |

### Before you upgrade to 4.0.0

- **Memory and CPU.** The installer refuses a host with less than 2 GB of RAM (below 1800 MB reported) and an
  arm64 host (the images are amd64 only). Nothing is installed in either case. See [Requirements](Requirements).
- **Your own containers.** A container you added to the compose project that uses MySQL or Redis must join the
  `atglance_data` network, or it can no longer reach them.
- **Settings › Site.** The organization logo upload and the announcement section are hidden for now.

Full list: [CHANGELOG](https://github.com/AtGlance-system/atGlance/blob/Version4.0.0-cloud-connect/CHANGELOG.md).

## atglance CLI 4.0.0

Pre-release packages (built with Go 1.26.12, not signed) are on the
[`Version4.0.0-cli-packages`](https://github.com/AtGlance-system/Atglance-CLI/tree/Version4.0.0-cli-packages/packages/4.0.0) branch of the CLI repository, with their SHA-256 values. Download
addresses use that branch name in place of `main` until the release.

- **Windows installer** `atglance-setup_4.0.0_windows_<arch>.exe` (`amd64`, `arm64`, `386`): installs to
  `C:\Program Files\AtGlance`, adds it to the PATH and to Settings › Apps, and stores the console URL. Silent:
  `/quiet /console-url=https://console.example.com:8002`.
- **Linux and macOS installer** `install.sh` in each `.tar.gz`: `sudo ./install.sh --console-url URL`.
- **`.deb` and `.rpm`** store the console URL given in `ATGLANCE_CONSOLE_URL` at install time.
- `atglance login --server URL --server-only` stores only the console URL; the first login then asks only for the
  API key.
- A sandboxed agent service on Linux (`sudo atglance agent install` again after upgrading) and staged agent
  updates.

Install steps: [Install the CLI](CLI-Install#40-installers-pre-release). Full list: the
[CLI changelog](https://github.com/AtGlance-system/Atglance-CLI/wiki/Changelog).
