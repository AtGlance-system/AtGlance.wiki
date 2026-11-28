# The atglance CLI

`atglance` is the command line tool that runs on each server. It does two jobs:

1. **Server health, on its own.** It shows every systemd service on a Linux server: whether it runs, how long it
   has been up, which ports it listens on, and whether it logged errors or warnings in the last 24 hours. No
   console, no account and no sudo are needed for this.
2. **Connect the server to the Management Console.** With a console, it registers the server, backs up the unit
   file of every service as a version, compares and restores versions safely, and runs a daily check and sync.
   From CLI 3.0, its **agent** keeps the server live in the console's Agent Monitoring.

It is one static binary of about 3 MB. It installs no background service, opens no port and uses no resources
when it is not running (the agent is optional and only runs when you install it).

![atglance status: application and system services with state, uptime, ports and health](https://atglance.live/screenshots/cli/cli-status.png)

## Features

| Feature | What it does | Commands |
|---|---|---|
| **Health** | Every running or failed service on one screen: state, uptime, listening ports, health. Application services first, then the operating system's own. Exit code 3 when a service is Failed or Restarting, so it works as a monitoring check. | `status`, `watch` |
| **Service detail** | One service in depth: type, unit file, main PID, restarts, ports, errors and warnings in the last 24 hours. | `service <name>` |
| **JSON for scripts** | Every loaded service as JSON (`schema_version` 2), with an optional log summary. | `export`, `status -o json` |
| **Registration** | Log in with your personal API key, then register. The server makes its own system key and keeps it readable only by root. Keys are never accepted as arguments. | `login`, `whoami`, `logout`, `system register`, `system status`, `system deregister`, `system reactivate`, `system rotate-key` |
| **Config backups** | Every change to every unit file, versioned in the console. Unchanged files are skipped. Backups wait in an offline queue when the console is down. | `sync`, `config backup`, `config list`, `config pull`, `config diff` |
| **Safe restore** | Shows the diff, asks, keeps a copy of the live file, writes, restarts, waits until stable and rolls back if the restart fails. Refuses to restore the SSH service over SSH. | `config restore` |
| **Health check** | One command checks the whole setup: settings, console, token, clock, system, systemd, journal, offline queue, key expiry and the schedule. | `check` (alias `doctor`) |
| **Daily schedule** | A cron job runs a check around 06:00 and a sync at night, at random minutes, with a service account key (never your personal key). | `schedule enable`, `schedule disable`, `schedule status` |
| **Security log** | Organisation admins read failed, successful and locked force actions, and the locked accounts. | `security events`, `security lockouts` |
| **Agent** (3.0) | One outbound, encrypted connection to the console for live monitoring. Linux, Windows Server and macOS. | `agent install`, `agent start`, `agent status`, `agent logs` |
| **Moves from 1.x** | Install over 1.x: settings are imported, the system keeps its id and key, and the old flags still work. | (automatic) |

Performance: on a Raspberry Pi (armv7), `status` takes 0.14 s of CPU and under 8 MB of memory (1.x took 3.45 s).
`watch` runs at low CPU priority and uses about 1 % of one core.

## What the console gives the CLI

The CLI talks to the console's **REST API v1** through the API gateway on port **8002** (`http://<console>:8002`,
or your HTTPS address). These console features are what the CLI commands use:

| In the console | Used by the CLI for |
|---|---|
| **Settings > API keys**: personal API keys (`atgla-...`) | `atglance login`. Each person logs in with their own key. |
| **Service accounts** and their keys (`atgsa-...`) | Scheduled runs (`check --scheduled`, `sync --scheduled`): `system register --service-account` or `system service-account set`. |
| **Systems** | Every registered server, with its id, name, tags, workspace and status (active or inactive). |
| **Config backups** | Every version of every unit file, with its SHA-256, author and type (system or application). View, download, compare. |
| **Workspaces** | `system register --workspace ID` puts the server in a workspace. |
| **Activity log and security events** | `atglance security events` and `security lockouts`. |
| **Notifications** | Expiry notices for API keys and service account keys, sent by the daily `check --scheduled`. |
| **Agent Monitoring** (console 3.0, premium) | The `atglance agent`: servers, heartbeats, metrics, service heartbeat, alerts and requests. See [CLI agent](CLI-Agent). |
| **Remote Tunnel** (console 3.0, premium) | Servers without a direct route to the console reach it on `127.0.0.1:8002` through a reverse tunnel. |

## A typical workflow

| Step | Command | What happens |
|---|---|---|
| 1. Log in | `sudo atglance login` | Saves the console URL and your personal API key, read from a hidden prompt. |
| 2. Register | `sudo atglance system register` | The server joins a workspace and keeps its own system key, readable only by root. |
| 3. Check | `sudo atglance check` | Every part of the setup in one list: ok, warn or fail. |
| 4. Back up | `sudo atglance sync` | Every changed unit file is uploaded as a new version. Unchanged files are skipped. |
| 5. Compare | `sudo atglance config diff <id>` | See how a stored version differs from the live file before you restore it. |
| 6. Automate | `sudo atglance schedule enable` | A daily check and sync from cron, with the service account key. |

Step by step: [CLI workflows](CLI-Workflows). Every command and option: [CLI commands](CLI-Commands).

## Where state lives

All files are readable only by root.

| Path | Content |
|---|---|
| `/etc/atglance/config.json` (0600) | Console URL and your personal API key |
| `/var/lib/atglance/identity.json` (0600) | The system id and system key |
| `/var/lib/atglance/service-account.json` (0600) | The service account key for scheduled runs |
| `/var/lib/atglance/queue/` (0700) | Backups waiting for the console |
| `/var/lib/atglance/backups/<service>/` | Local copies from `--local` and from `config restore` |
| `/var/lib/atglance/pulled/<service>/` | Files from `config pull` |
| `/var/lib/atglance/state/last-pushed.json` | What was last pushed per service, to skip unchanged files |
| `/var/lib/atglance/sync.lock` | Only one sync runs at a time |
| `/etc/cron.d/atglance` | The daily schedule from `schedule enable` |

## Requirements

- Linux with **systemd 230** or newer. Packages for Debian, Ubuntu and Raspberry Pi OS (amd64, arm64, armhf),
  RHEL, Rocky, Alma, Fedora and openSUSE (x86_64, aarch64), and a `.tar.gz` for any other systemd Linux.
- No other packages: no Python, no libraries. `journalctl` (part of systemd) is used only for log counts.
- For the console commands: a Management Console with API v1, reachable on port 8002 (or HTTPS).
- For the agent: CLI 3.0 or later. It also runs on Windows Server and macOS. See [CLI agent](CLI-Agent).

The full manual is installed with the package: `man atglance`. Online: [atglance.live/cli](https://atglance.live/cli)
and the [CLI reference](https://atglance.live/docs/cli).

Next: [Install the CLI](CLI-Install).
