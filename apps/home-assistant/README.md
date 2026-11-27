# Home Assistant

Integrates smart devices and provides dashboards and automations.

[Step-by-step installation guide](INSTALL.md)

## Install and verify

Follow the [Compose deployment steps](../../README.md#deploy-or-update-a-compose-app) and review the settings from `.env.example` for this Pi.

This template uses Home Assistant Container with host networking for local discovery. Limit access to port `8123` to the intended network. Complete onboarding and test one integration. Add USB devices and D-Bus as needed using the official guide. Keep native backups and the recovery key outside Git.

## Update

Follow the [Compose update steps](../../README.md#deploy-or-update-a-compose-app) and repeat the verification above. [Official documentation](https://www.home-assistant.io/installation/raspberrypi-other/)
