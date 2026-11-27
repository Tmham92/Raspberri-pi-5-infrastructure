# Install and configure Home Assistant

Run the Pi commands from the repository root unless a step specifies your own computer. [Toolkit prerequisites](../../README.md#set-up-a-new-pi)

## 1. Prepare the Pi

Use 64-bit Raspberry Pi OS and check whether the intended integrations need USB access or D-Bus. Check that host port `8123` is available and restrict access to the intended network.

## 2. Configure the deployment

```bash
cd apps/home-assistant
test -e .env || cp .env.example .env
nano .env
```

Set `TZ` to your time zone. Add only required USB devices and D-Bus mounts to a local Compose override using the official guide. On Linux, prefer a stable `/dev/serial/by-id/` path for supported USB adapters. For repeatable installs, record the chosen image tag or digest.

## 3. Start the application

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

## 4. Complete setup

Open `http://PI_LAN_IP:8123`, create the administrator account, and set location, time zone and units. Add one integration through Settings. Create a native backup and store its recovery key separately.

## 5. Verify the installation

Confirm the integration produces a current entity state. Restart the container with `docker compose restart` and confirm the integration and settings persist. If the service fails to start, inspect `docker compose logs --tail=100` locally.

[Official documentation](https://www.home-assistant.io/installation/raspberrypi-other/)
