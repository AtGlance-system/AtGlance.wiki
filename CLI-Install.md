# Install the CLI

Download the package for your system from [atglance.live/downloads](https://atglance.live/downloads#cli).
Every file has a published SHA-256 checksum. The package installs `/usr/bin/atglance`, the man page and bash
completion. It adds no service and no cron job.

## Install or upgrade

Replace the file name with the version and architecture you downloaded.

```bash
# Debian, Ubuntu, Raspberry Pi OS (amd64, arm64 or armhf)
sudo apt-get install -y ./atglance_2.2.0_arm64.deb

# RHEL, Rocky, Alma, Fedora, openSUSE (x86_64 or aarch64)
sudo rpm -Uvh atglance-2.2.0-1.aarch64.rpm

# Any other Linux with systemd: unpack and copy the binary
tar -xzf atglance_2.2.0_linux_amd64.tar.gz
sudo cp atglance_2.2.0_linux_amd64/atglance /usr/local/bin/

atglance version
```

Optional: check the download against the checksum on the downloads page:

```bash
sha256sum atglance_2.2.0_arm64.deb
```

The package has no dependencies. To upgrade, install the new package the same way. For the agent (Agent
Monitoring), install CLI **3.0 or later**: see [CLI agent](CLI-Agent) for Windows Server and macOS.

## Move a 1.x host to v2

1. Install the v2 package over 1.x, as above. The 1.x Python files are replaced.
2. Run any console command with sudo, for example `sudo atglance whoami`. The first run imports the 1.x settings:

   ```text
   note: moved 1.x settings from /home/pi/.config/atglance/config.json to /etc/atglance/config.json (old files left in place)
   ```

3. The host keeps its system id and key, so it does not register again. A 1.x URL without a port (for example
   `http://192.168.1.7`) becomes `http://192.168.1.7:8002`, as in 1.x.
4. Confirm with `sudo atglance check`. The `system` line must show the host as `active`.

The 1.x files (`~/.config/atglance/config.json`, `atgla_validation_hash` in `/etc/environment`) are left
untouched, so reinstalling the 1.x package brings the old setup back. The old 1.x flags still work: see
[CLI commands](CLI-Commands#old-1x-flags).

## Remove the CLI

```bash
sudo apt-get remove atglance            # or: sudo rpm -e atglance
sudo rm -rf /etc/atglance /var/lib/atglance   # only to drop the console login and the system identity too
```

`purge` also deletes the schedule file `/etc/cron.d/atglance`. Removing `/var/lib/atglance/identity.json` loses
the host's system key: the host then has to register again. To retire the server in the console too, run
`sudo atglance system deregister` before you remove the CLI.

Next: [connect the server to the console](CLI-Workflows#connect-a-new-server-to-the-console).
