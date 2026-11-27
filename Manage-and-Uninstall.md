# Manage and uninstall

Run these in the install directory (`/opt/atglance`, or `C:\ProgramData\AtGlance` on Windows).

| Task | Command |
|---|---|
| Status | `docker compose ps` |
| Logs | `docker compose logs -f app` (or `worker`, `scheduler`, `gateway`) |
| Restart | `docker compose restart` |
| Stop | `docker compose down` (data is kept in the volumes) |
| Start | `docker compose up -d` |
| Uninstall and delete all data | `docker compose down -v` — **deletes the database and every stored file** |

Data lives in three Docker volumes: `atglance_db-data` (MySQL), `atglance_app-storage` (the app's `.env`,
`APP_KEY` and stored files) and `atglance_redis-data`.

Before uninstalling for good, [back up](Backup-and-Restore) the database and `APP_KEY`.
