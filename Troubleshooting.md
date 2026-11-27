# Troubleshooting

| Symptom | Check |
|---|---|
| `docker compose pull` says `denied` or `unauthorized` on ghcr.io | The images must be public on the GitHub Container Registry. Or use Docker Hub: `ATGLANCE_REGISTRY=atglance` |
| Installer or updater says Docker Compose is too old | 2.23 or newer is needed. The Linux installer upgrades the plugin; on Windows update Docker Desktop |
| Updater ends with "a check failed" (exit code 2) | Read the lines marked `✗`. The update is applied; follow `ROLLBACK.txt` in the printed backup folder ([Rollback](Rollback)) |
| Updater says "No AtGlance install in /opt/atglance" | Pass the install directory: `--dir DIR` (Linux) or `-Dir DIR` (Windows) |
| Installer says a port is in use | Another program uses 8000 or 8002. Stop it: the CLI expects these ports |
| CLI says `Connection refused` or times out | Port 8002 (or 8000 for logout) is closed between the server and the console host |
| CLI gets 404 | The URL points at 8000 or ends in `/api`. Use `http://<host>:8002` |
| App never becomes healthy | `docker compose logs app`. `migrations failed` means it cannot reach MySQL: check `DB_PASSWORD` |
| App log shows `Access denied for user 'atglance'` | The database volume was created with other passwords than those in `.env` (below) |
| Worker or scheduler exits with `/app/storage/.env not found` | The app has not started yet, or they do not share the `app-storage` volume |
| HTTP 500 on every page after a restore or key change | `APP_KEY` changed. Restore the saved `/app/storage/.env` |
| Scheduled backups run twice | More than one scheduler runs. Keep exactly one |
| PowerShell: "running scripts is disabled" | `powershell -ExecutionPolicy Bypass -File .\atglance-installer.ps1` |

## "Access denied for user 'atglance'" after an update

MySQL stores `DB_PASSWORD` and `DB_ROOT_PASSWORD` in the `atglance_db-data` volume when the volume is first
created and ignores later changes. If `.env` holds other values, the app is locked out (the database itself
still shows `healthy`).

1. Find the passwords the volume was created with (an older `.env`, or a copy in `backups/update-*/`).
2. Test a candidate (`1` means it is right):

   ```bash
   docker exec -e P='<password>' ce-atglance-db sh -c 'MYSQL_PWD="$P" mysql -uatglance -P23306 -h127.0.0.1 -e "select 1"'
   ```

3. Back up `.env`, set `DB_PASSWORD` and `DB_ROOT_PASSWORD` to the working values (leave `REDIS_PASSWORD`), then:

   ```bash
   docker compose up -d --force-recreate
   docker logs --tail 20 ce-atglance-app
   ```

More: [INSTALLATION-UPDATE.md](https://github.com/AtGlance-system/atGlance/blob/main/INSTALLATION-UPDATE.md#troubleshooting).
