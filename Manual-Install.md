# Manual install with Docker Compose

Use this when you cannot run the installer. You need Docker Engine with the Compose plugin (2.23+) and `git`.

## Linux

```bash
# 1. Clone the repository
sudo git clone https://github.com/AtGlance-system/atGlance.git /opt/atglance
cd /opt/atglance

# 2. Create the settings file and set three long random passwords
sudo cp .env.example .env
sudo sed -i "s/^DB_PASSWORD=.*/DB_PASSWORD=$(openssl rand -hex 24)/; s/^DB_ROOT_PASSWORD=.*/DB_ROOT_PASSWORD=$(openssl rand -hex 24)/; s/^REDIS_PASSWORD=.*/REDIS_PASSWORD=$(openssl rand -hex 24)/" .env

# 3. Pull the images and start everything
sudo docker compose pull
sudo docker compose up -d

# 4. Check: eight containers Up, app healthy
sudo docker compose ps
```

## Windows (PowerShell as administrator)

```powershell
git clone https://github.com/AtGlance-system/atGlance.git C:\ProgramData\AtGlance
cd C:\ProgramData\AtGlance
Copy-Item .env.example .env
# edit .env: set DB_PASSWORD, DB_ROOT_PASSWORD and REDIS_PASSWORD to long random values
docker compose pull
docker compose up -d
```

> The two MySQL passwords are fixed into the database volume the first time it is created. Set them before the
> first `docker compose up` and do not change them later in `.env` alone.

Here the clone is the install directory, so the scripts never remove it. To upgrade it later:

```bash
cd /opt/atglance && sudo git pull && sudo docker compose pull && sudo docker compose up -d --remove-orphans
```

Next: [After the install](After-the-Install).
