# FAQ

**Do I need the source code?**
No. The console runs from the published images; this repository has only the compose files, scripts and guides.

**Is there a cost?**
The Community Edition and its free features need a (free) licence from atglance.live. Premium features, such
as NFS Storage and Azure Storage, need a licence that includes them.

**Which registry should I use?**
Either. The GitHub Container Registry (`ghcr.io/atglance-system/atglance`) is the default for new installs; Docker Hub
(`atglance/*`) has the same images. See [Images and registries](Images-and-Registries).

**Can I run it on ARM (Raspberry Pi, Graviton)?**
Not yet: the images are published for `linux/amd64` only. The `atglance` CLI on your servers runs on ARM.

**Can I change the ports?**
The web console port can be changed (`--port`, `APP_PORT`), but the CLI expects 8000 and 8002. Keep them, or put a
proxy in front.

**Does an upgrade lose data?**
No. The updater backs up the database first, keeps data, passwords and settings, and checks the database after
the update. See [Upgrade](Upgrade).

**How do I go back to the previous release?**
Follow `ROLLBACK.txt` in the update's backup folder: [Rollback](Rollback).

**Where is the full guide?**
[INSTALLATION-UPDATE.md](https://github.com/AtGlance-system/atGlance/blob/main/INSTALLATION-UPDATE.md), including container services
(ECS on Fargate, Kubernetes). Release notes: [CHANGELOG.md](https://github.com/AtGlance-system/atGlance/blob/main/CHANGELOG.md).
