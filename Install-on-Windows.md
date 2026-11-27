# Install on Windows

## 1. Run the installer

Open PowerShell **as administrator** (Start menu, search PowerShell, right-click, Run as administrator):

```powershell
irm https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.ps1 | iex
```

Or download it first, then run it:

```powershell
irm https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.ps1 -OutFile atglance-installer.ps1
powershell -ExecutionPolicy Bypass -File .\atglance-installer.ps1
```

The installer checks administrator rights, CPU and memory, checks that Docker Desktop runs in Linux
containers mode, then runs the updater (`atglance_update.ps1`). It creates `C:\ProgramData\AtGlance` with
`docker-compose.yml` and `.env` (random passwords, readable only by Administrators and SYSTEM), pulls the
images, starts the containers, waits until they are healthy and prints the URL of the setup wizard.

### Options

Pass them to the script, or set the environment variable when you pipe it to `iex`:

```powershell
$env:ATGLANCE_DIR = "D:\atglance"
irm https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance-installer.ps1 | iex
```

| Option | Environment variable | Default | What it does |
|---|---|---|---|
| `-Port` | `APP_PORT` | `8000` | Port of the web console. Keep 8000 |
| `-Dir` | `ATGLANCE_DIR` | `C:\ProgramData\AtGlance` | Install directory |
| `-Registry` | `ATGLANCE_REGISTRY` | `ghcr.io/atglance-system/atglance` | Image registry (`atglance` = Docker Hub) |
| `-KeepClone` | `ATGLANCE_KEEP_CLONE=1` | off | Keep the git clone the installer ran from |

### If PowerShell blocks the script

"Running scripts is disabled on this system" means the execution policy is too strict:

| Option | Command |
|---|---|
| Run once with a bypass (recommended) | `powershell -ExecutionPolicy Bypass -File .\atglance-installer.ps1` |
| Allow it in this window | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` |
| File downloaded in a browser is blocked | `Unblock-File .\atglance-installer.ps1` |

## 2. Check and open the firewall

```powershell
cd C:\ProgramData\AtGlance
docker compose ps
```

Allow inbound TCP **8000** and **8002** in Windows Firewall.

Next: [After the install](After-the-Install).
