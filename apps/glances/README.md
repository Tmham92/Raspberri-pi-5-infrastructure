# Glances

Displays host metrics such as CPU usage, memory and load.

[Step-by-step installation guide](INSTALL.md)

## Install and verify

Follow the [Compose deployment steps](../../README.md#deploy-or-update-a-compose-app) and review the settings from `.env.example` for this Pi.

Open port `61208` through an SSH tunnel and check that the dashboard shows the host's CPU and memory metrics. The template runs without Docker socket access. Use cAdvisor for container metrics.

## Update

Follow the [Compose update steps](../../README.md#deploy-or-update-a-compose-app) and repeat the verification above. [Official documentation](https://github.com/nicolargo/glances)
