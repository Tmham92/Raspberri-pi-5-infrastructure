# Install and configure Nginx Proxy Manager

Run the Pi commands from the repository root unless a step specifies your own computer. [Toolkit prerequisites](../../README.md#set-up-a-new-pi)

## 1. Prepare the Pi

Choose the LAN address for the proxy and check the HTTP, HTTPS and admin ports. Identify one test backend and the hostname you want to use.

## 2. Configure the deployment

```bash
cd apps/nginx-proxy-manager
test -e .env || cp .env.example .env
nano .env
```

Set `PROXY_BIND` to the Pi's LAN address for LAN clients. Keep `127.0.0.1` for a local trial. Leave the admin interface on loopback and choose unused host ports. For repeatable installs, record the chosen image tag or digest.

## 3. Start the application

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

## 4. Complete setup

Use an SSH tunnel to the configured admin port and complete the initial account setup. Add a Proxy Host with the DNS name, backend scheme, backend address and backend port. Use an address reachable from the proxy container. Point the hostname to the proxy, then choose a certificate and the appropriate validation method for your environment. [SSH tunnel example](../../README.md#deploy-or-update-a-compose-app)

## 5. Verify the installation

Request the hostname from a client, for example with `curl -I https://YOUR_HOSTNAME`. Confirm the expected backend responds and TLS validates. Check that the admin port is reachable only through the intended access path. If the service fails to start, inspect `docker compose logs --tail=100` locally.

[Official documentation](https://nginxproxymanager.com/setup/)
