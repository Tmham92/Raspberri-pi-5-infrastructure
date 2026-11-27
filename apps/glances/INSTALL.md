# Install and configure Glances

Run the Pi commands from the repository root unless a step specifies your own computer. [Toolkit prerequisites](../../README.md#set-up-a-new-pi)

## 1. Prepare the Pi

Pick a local port for the web dashboard. The default is `61208`.

## 2. Configure the deployment

```bash
cd apps/glances
test -e .env || cp .env.example .env
nano .env
```

Set `WEB_PORT` if the default is in use. The web interface binds to loopback. For repeatable installs, record the chosen image tag or digest.

## 3. Start the application

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

## 4. Complete setup

Open an SSH tunnel to the chosen port and browse to the forwarded local URL. The template provides host monitoring. Use the cAdvisor module if you also need container-level metrics. [SSH tunnel example](../../README.md#deploy-or-update-a-compose-app)

## 5. Verify the installation

Confirm that the dashboard loads and shows CPU and memory readings that refresh. If the service fails to start, inspect `docker compose logs --tail=100` locally.

[Official documentation](https://github.com/nicolargo/glances)
