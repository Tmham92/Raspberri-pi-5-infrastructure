# Nginx Proxy Manager

Routes web traffic to backend services and manages TLS certificates.

[Step-by-step installation guide](INSTALL.md)

## Install and verify

Follow the [Compose deployment steps](../../README.md#deploy-or-update-a-compose-app) and review the settings from `.env.example` for this Pi.

Open the admin interface through an SSH tunnel to port `81` and complete first-time setup. To make the proxy reachable on the LAN, set `PROXY_BIND` to the Pi's fixed LAN address. Use a backend address reachable from the proxy container. Check routing and TLS using a test host. Configure DNS and any port forwarding for the individual site.

## Update

Follow the [Compose update steps](../../README.md#deploy-or-update-a-compose-app) and repeat the verification above. [Official documentation](https://nginxproxymanager.com/setup/)
