# Connect servers

Each Linux server runs the `atglance` CLI and reports to the console through the API gateway on port **8002**.

1. In the console, open **Settings** and create an API key. It starts with `atgla-`.
2. On the server, install the `atglance` CLI (`.deb`, `.rpm` or `.tar.gz` from the AtGlance downloads page).
3. Log in with the gateway address and paste the key when asked:

   ```bash
   sudo atglance login --server http://<console-host>:8002
   ```

   Behind a load balancer with TLS: `https://<your-domain>:8002`.
4. Register the server, back up its services and check the connection:

   ```bash
   sudo atglance system register
   sudo atglance config backup --all && sudo atglance check
   ```

5. Optional: a daily check and sync with a service account key: `sudo atglance schedule enable`.

The server appears under **Systems** in the console.

More: every step in [CLI workflows](CLI-Workflows), every command in [CLI commands](CLI-Commands), and live
monitoring with the [CLI agent](CLI-Agent).

| Problem | Check |
|---|---|
| `Connection refused` or a time-out | Port 8002 (and 8000 for logout) is closed between the server and the console host |
| HTTP 404 | The URL points at port 8000 or ends in `/api`. Use `http://<host>:8002` |
