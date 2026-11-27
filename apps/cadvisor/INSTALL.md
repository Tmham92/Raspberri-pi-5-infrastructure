# Install and configure cAdvisor

Run the Pi commands from the repository root unless a step specifies your own computer. [Toolkit prerequisites](../../README.md#set-up-a-new-pi)

## 1. Prepare the Pi

Get the Pi administrator's approval for privileged host monitoring. Check that `/dev/kmsg` and `/dev/disk` are available on the host.

## 2. Configure the deployment

```bash
cd apps/cadvisor
test -e .env || cp .env.example .env
nano .env
```

Run `docker info --format '{{.DockerRootDir}}'` and set `DOCKER_ROOT` to the result. Set `WEB_PORT` if local port `8080` is already in use. For repeatable installs, record the chosen image tag or digest.

## 3. Start the application

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

## 4. Complete setup

Open an SSH tunnel to the chosen port and browse to the forwarded local URL. Keep the dashboard on loopback unless the administrator has configured a protected access path. [SSH tunnel example](../../README.md#deploy-or-update-a-compose-app)

## 5. Verify the installation

Confirm that running containers appear and that their CPU and memory counters update. If the service fails to start, inspect `docker compose logs --tail=100` locally.

[Official documentation](https://github.com/google/cadvisor)
