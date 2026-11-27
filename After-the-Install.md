# After the install

## Run the setup wizard

Open `http://<server-ip>:8000` (or your domain). The wizard asks for:
- the organization name;
- your super admin account (email and password);
- the IP address;
- the licence file (`.atgl`), generated on atglance.live › Licences and uploaded within 3 hours of generating
  it. The wizard shows its details and does not install without a valid file.

It ends on a summary page (`/install/info`). Save what it shows: the page is only available until the first
login. Then log in with the super admin account.

## Back up the app key

The app creates `APP_KEY` on first start, in `/app/storage/.env`. It encrypts stored secrets (S3, SMTP and SSO
passwords, API keys). Save a copy somewhere safe:

```bash
docker exec ce-atglance-app grep APP_KEY /app/storage/.env
```

Without it, a restored database cannot decrypt its secrets.

## Next

- [Connect your servers](Connect-Servers).
- Your own domain with HTTPS: [Optional features](Optional-Features).
- Scheduled backups: [Backup and restore](Backup-and-Restore).
