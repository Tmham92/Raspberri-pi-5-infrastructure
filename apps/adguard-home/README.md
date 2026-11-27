# AdGuard Home

Filters DNS queries for devices on the local network.

[Step-by-step installation guide](INSTALL.md)

## Install and verify

Follow the [Compose deployment steps](../../README.md#deploy-or-update-a-compose-app) and review the settings from `.env.example` for this Pi.

Use web port `3000` and DNS port `53` in the setup wizard. Check that port `53` is available. To serve other devices, set `DNS_BIND` to the Pi's fixed LAN address. Test with one client before changing DHCP or router DNS. Access the admin interface through an SSH tunnel to port `3000`.

## Update

Follow the [Compose update steps](../../README.md#deploy-or-update-a-compose-app) and repeat the verification above. [Official documentation](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker)
