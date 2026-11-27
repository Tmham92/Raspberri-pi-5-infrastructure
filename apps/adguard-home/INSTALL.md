# Install and configure AdGuard Home

Run the Pi commands from the repository root unless a step specifies your own computer. [Toolkit prerequisites](../../README.md#set-up-a-new-pi)

## 1. Prepare the Pi

Check that TCP and UDP port 53 are available on the address you plan to use. If the Pi already runs a DNS resolver, choose a different bind address or resolve the conflict before starting.

## 2. Configure the deployment

```bash
cd apps/adguard-home
test -e .env || cp .env.example .env
nano .env
```

Keep `DNS_BIND=127.0.0.1` for a local trial. To serve the LAN, set it to the Pi's reserved LAN address. Set `ADMIN_PORT` if local port 3000 is in use. For repeatable installs, record the chosen image tag or digest.

## 3. Start the application

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

## 4. Complete setup

Open an SSH tunnel to the configured admin port and browse to the forwarded local URL. In the wizard, set the container's web port to `3000` and DNS port to `53`. Set an admin password. Under DNS settings, choose upstream resolvers and review the filter lists. [SSH tunnel example](../../README.md#deploy-or-update-a-compose-app)

## 5. Verify the installation

On a test client with `dig`, run `dig @PI_LAN_IP example.org` using the chosen address. Confirm the query appears in Query Log. Test blocking with a domain on an enabled list. Update router DNS only after the test succeeds. If the service fails to start, inspect `docker compose logs --tail=100` locally.

[Official documentation](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker)
