# Raspberry Pi Infrastructure Toolkit

A catalog and deployment toolkit for standalone applications on 64-bit Raspberry Pi OS. Choose the apps you need on each Pi. The administrator of that Pi manages its accounts, addresses, storage and access.

| Application | Purpose | Installation |
|---|---|---|
| [AdGuard Home](apps/adguard-home/) | Filters DNS queries for devices on the local network. | [Step-by-step guide](apps/adguard-home/INSTALL.md) |
| [Nginx Proxy Manager](apps/nginx-proxy-manager/) | Routes web traffic to backend services and manages TLS certificates. | [Step-by-step guide](apps/nginx-proxy-manager/INSTALL.md) |
| [Home Assistant](apps/home-assistant/) | Integrates smart devices and provides dashboards and automations. | [Step-by-step guide](apps/home-assistant/INSTALL.md) |
| [Glances](apps/glances/) | Displays host metrics such as CPU usage, memory and load. | [Step-by-step guide](apps/glances/INSTALL.md) |
| [cAdvisor](apps/cadvisor/) | Tracks CPU, memory and network usage per container. | [Step-by-step guide](apps/cadvisor/INSTALL.md) |
| [Tailscale](apps/tailscale/) | Provides private remote access through the administrator's tailnet. | [Step-by-step guide](apps/tailscale/INSTALL.md) |
| [Immich](apps/immich/) | Backs up and organizes photos and videos. | [Step-by-step guide](apps/immich/INSTALL.md) |

## Set up a new Pi

1. Install 64-bit Raspberry Pi OS and set up an SSH account for the administrator.
2. Install Docker Engine and the Compose plugin. Verify with `docker compose version` and `docker info`. The app guides assume Docker access on the Pi. [Docker Engine on Debian](https://docs.docker.com/engine/install/debian/)
3. Give the administrator access to this private repository or provide a reviewed export. The administrator uses their own GitHub account and registers each service with their own account.
4. Open the guide for the app you want to install and follow its verification steps. Start one app at a time.

## Deploy or update a Compose app

Run these commands in the selected directory under `apps/`. Create the local settings file first.

```bash
test -e .env || cp .env.example .env
```

Review `.env` before starting the app. For repeatable deployments, use a tested image tag or digest and record the version for the Pi. Then run:

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

Before updating, back up the app data and read the release notes. Set the target image version in `.env`, run the same Compose commands and repeat the app's verification steps. Rolling back a database migration may also require restoring the corresponding data.

To reach a management interface bound to the Pi's loopback address, open an SSH tunnel from your computer. Replace the ports and hostname with the values for your app and Pi.

```bash
ssh -N -L 61208:127.0.0.1:61208 admin@pi-host
```

Open `http://127.0.0.1:61208` on your computer. Keep Docker and app data, backups, credentials, private keys, certificate files and production settings outside Git. Follow the dedicated installation guides for Tailscale and Immich.
