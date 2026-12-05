# Troubleshooting

| Symptom | Check |
|---|---|
| `docker compose pull` says `denied` or `unauthorized` on ghcr.io | The images must be public on the GitHub Container Registry. Or use Docker Hub: `ATGLANCE_REGISTRY=atglance` |
| Installer or updater says Docker Compose is too old | 2.23 or newer is needed. The Linux installer upgrades the plugin; on Windows update Docker Desktop |
| Updater stops after `✓ Disk: … MB free, database … MB`, the console is not updated | Run with `curl … | sudo bash` swallowed by `docker exec -i`: [below](#updater-stops-after-the-disk-check) |
| Agent log: `expected handshake response status code 101 but got 502` | The agent gateway does not run, or the proxy drops WebSocket: [below](#agent-cannot-connect-101-but-got-502) |
| Updater ends with "a check failed" (exit code 2) | Read the lines marked `✗`. The update is applied; follow `ROLLBACK.txt` in the printed backup folder ([Rollback](Rollback)) |
| Updater says "No AtGlance install in /opt/atglance" | Pass the install directory: `--dir DIR` (Linux) or `-Dir DIR` (Windows) |
| Installer says a port is in use | Another program uses 8000 or 8002. Stop it: the CLI expects these ports |
| CLI says `Connection refused` or times out | Port 8002 (or 8000 for logout) is closed between the server and the console host |
| CLI gets 404 | The URL points at 8000 or ends in `/api`. Use `http://<host>:8002` |
| App never becomes healthy | `docker compose logs app`. `migrations failed` means it cannot reach MySQL: check `DB_PASSWORD` |
| App log shows `Access denied for user 'atglance'` | The database volume was created with other passwords than those in `.env` (below) |
| Worker or scheduler exits with `/app/storage/.env not found` | The app has not started yet, or they do not share the `app-storage` volume |
| HTTP 500 on every page after a restore or key change | `APP_KEY` changed. Restore the saved `/app/storage/.env` |
| HTTPS domain shows no styles, login does nothing (IP:8000 works) | The proxy does not send `X-Forwarded-Proto`, or the console is older than 3.0-beta-3: [below](#https-domain-no-styles-and-login-does-nothing) |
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

## HTTPS domain: no styles, and login does nothing

http://<server-ip>:8000 looks fine, but https://<your-domain> shows plain text, no logo, and Log in does nothing (http://<your-domain> may work). A reverse proxy on the server (aaPanel, nginx, Apache) or a load balancer ends HTTPS and forwards the domain to port 8000. The browser console shows "Mixed Content" errors.

**Cause:** the page links its styles, logo and login form with `http://`. On an HTTPS page the browser blocks them as mixed content, so the page has no styles and Log in does nothing. Two things must both be right:

- The proxy must tell the console the visitor used HTTPS: the header `X-Forwarded-Proto`. aaPanel's reverse proxy and proxy project do not send it.
- The console's built-in proxy (port 8000) must pass that header on. Consoles before 3.0-beta-3 replace it with `http`. Fixed in 3.0-beta-3.

#### 1. Find which part is missing

Run these from any computer:

```bash
curl -s https://<your-domain>/ | grep -o 'action="[^"]*/login"'
curl -s -H 'X-Forwarded-Proto: https' https://<your-domain>/ | grep -o 'action="[^"]*/login"'
```

- First command shows `https://`: nothing is wrong. Reload the page with Ctrl+Shift+R.
- Only the second shows `https://`: the proxy does not send the header. Do step 2.
- Both show `http://`: the console drops the header. Do step 3, then step 2.

#### 2. Send X-Forwarded-Proto from the proxy

**nginx:** in the site's `location /` block, next to `proxy_pass http://127.0.0.1:8000;`:

```nginx
proxy_set_header Host $host;
proxy_set_header X-Forwarded-Proto $scheme;
```

Then run `sudo nginx -t && sudo nginx -s reload`.

**aaPanel (Website, Reverse proxy):** open the site, Reverse proxy, Config file, and add `proxy_set_header X-Forwarded-Proto $scheme;` after the other `proxy_set_header` lines. Save.

**aaPanel proxy project (the Config file cannot be edited):** add the line over SSH:

```bash
F=$(sudo grep -rl "<your-domain>" /www/server/panel/vhost/nginx/ | xargs sudo grep -l "proxy_pass http://127.0.0.1:8000" | head -1); echo "$F"
sudo cp "$F" "$F.bak"
sudo grep -q "X-Forwarded-Proto" "$F" || sudo sed -i '/proxy_set_header REMOTE-HOST/a\      proxy_set_header X-Forwarded-Proto $scheme;' "$F"
sudo nginx -t && sudo nginx -s reload
```

aaPanel can rewrite this file when you change the proxy settings in the panel; run the commands again then. A `proxy_set_header` in the site's extension folder does not help: nginx ignores it in a location that sets its own headers.

**Apache:** in the HTTPS virtual host, next to `ProxyPass / http://127.0.0.1:8000/`:

```apache
ProxyPreserveHost On
RequestHeader set X-Forwarded-Proto "https"
```

Every new site or domain in the panel needs this again.

#### 3. Consoles before 3.0-beta-3: let the built-in proxy pass the header

Update to 3.0-beta-3 or later. Until then, create `docker-compose.override.yml` next to `docker-compose.yml` in the install folder (`/opt/atglance` by default; `cd` there first):

```yaml
services:
  app:
    configs:
      - source: caddyfile
        target: /etc/caddy/Caddyfile

configs:
  caddyfile:
    content: |
      {
      	admin off
      	auto_https disable_redirects
      	servers {
      		trusted_proxies static private_ranges
      	}
      	storage file_system /app/storage/caddy
      	on_demand_tls {
      		ask http://127.0.0.1:8000/api/internal/domain/tls-allowed
      	}
      }
      (atglance_limits) {
      	@internal path /api/internal/*
      	respond @internal 404
      	request_body {
      		max_size 12MB
      	}
      }
      (atglance_upstream) {
      	import atglance_limits
      	reverse_proxy 127.0.0.1:8000 {
      		header_up X-AtGlance-Proxy builtin
      	}
      }
      :8080 {
      	import atglance_limits
      	reverse_proxy 127.0.0.1:8000 {
      		header_up X-AtGlance-Proxy direct
      	}
      }
      :80 {
      	import atglance_upstream
      }
      :443 {
      	tls {
      		get_certificate http http://127.0.0.1:8000/api/internal/domain/certificate
      		on_demand
      		issuer acme
      		issuer internal
      	}
      	import atglance_upstream
      }
```

Then, in the install folder:

```bash
sudo docker compose config --quiet && echo OK
sudo docker compose up -d app
sudo docker exec ce-atglance-app grep -c trusted_proxies /etc/caddy/Caddyfile
```

`config` must print `OK` without `WARN` lines (a `WARN ... variable is not set` means you are not in the install folder: its `.env` is missing). The last command prints `1`. Docker Compose 2.23.1 or newer is needed.

**Remove the override when you update to 3.0-beta-3 or later:** the updater keeps it, and it would replace the newer image's proxy settings. `sudo rm docker-compose.override.yml && sudo docker compose up -d app`.

#### 4. Check again

Run the first command of step 1. It must show `action="https://<your-domain>/login"`. Reload the page with Ctrl+Shift+R.

Optional: in the console (log in on `http://<server-ip>:8000`), Site Settings, Plugins, turn on **Custom Domain & HTTPS**, enter your domain and choose **Handled by my platform**. Mails then link to the domain.

Servers running the atglance CLI still connect on port 8002 of the same host. Keep that port open; the domain only fronts the web console.

More: [INSTALLATION-UPDATE.md](https://github.com/AtGlance-system/atGlance/blob/main/INSTALLATION-UPDATE.md#troubleshooting).

## Updater stops after the disk check

`curl -fsSL https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance_update.sh | sudo bash`
prints the checks up to `✓ Disk: … MB free, database … MB` and returns to the prompt: no backup, no update, no error.

**Cause:** piped, the script is bash's standard input. The updater runs the database through `docker exec -i`, and
Docker reads standard input, so it swallowed the rest of the script. The scripts now read the whole script before
running it (fixed on `main`); older copies still stop.

**Fix:** run a downloaded copy:

```bash
curl -fsSL https://raw.githubusercontent.com/AtGlance-system/atGlance/main/scripts/atglance_update.sh -o /tmp/atglance_update.sh
sudo bash /tmp/atglance_update.sh --yes
```

## Agent cannot connect: 101 but got 502

`sudo atglance agent logs` repeats:

```
"msg":"disconnected","error":"connect <console>/agent/v1/connect: failed to WebSocket dial: expected handshake response status code 101 but got 502"
```

The agent goes proxy (for example aaPanel nginx) → console port 8000 (built-in Caddy) → `agent-gateway:8090`. A
502 means the agent gateway does not answer: the Agent Monitoring overlay is not deployed, or the Agent Monitoring
plugin is off (turning it off stops its containers).

1. On the console server, find where it breaks:

   ```bash
   docker ps --format '{{.Names}}\t{{.Status}}' | grep -E 'agent|tsdb'
   curl -s -o /dev/null -w '%{http_code}\n' -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
     -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGVzdA==' http://127.0.0.1:8000/agent/v1/connect
   ```

   `502`: the gateway is down (step 2). `401` or `400`: the gateway works; fix the proxy (step 3).
2. Deploy Agent Monitoring. Update the console to 3.0.0 first ([above](#updater-stops-after-the-disk-check)), then:

   ```bash
   cd /opt/atglance
   grep -q '^ATGLANCE_AGENT_GATEWAY_SECRET=' .env || echo "ATGLANCE_AGENT_GATEWAY_SECRET=$(openssl rand -hex 32)" | sudo tee -a .env
   grep -q '^TSDB_PASSWORD=' .env || echo "TSDB_PASSWORD=$(openssl rand -hex 24)" | sudo tee -a .env
   sudo docker compose -f docker-compose.yml -f docker-compose.agents.yml up -d
   ```

   Then turn it on in the console: **Admin Settings › Plugins › Agent Monitoring › Enable** (the licence must
   include Agent Monitoring).
3. Proxy: let WebSocket through. In `location /` of the site (aaPanel:
   `/www/server/panel/vhost/nginx/<domain>.conf`):

   ```nginx
   proxy_http_version 1.1;
   proxy_set_header Upgrade $http_upgrade;
   proxy_set_header Connection "upgrade";
   proxy_set_header Host $host;
   proxy_set_header X-Forwarded-Proto $scheme;
   proxy_read_timeout 3600s;
   ```

   Then `nginx -t && nginx -s reload`.
4. `sudo atglance agent restart` and `sudo atglance agent status` (Connection: connected, Console: live). Log the CLI
   in with `https://` (`sudo atglance login --server https://<domain>`, then `sudo atglance agent install`) so the
   agent uses `wss://`.
