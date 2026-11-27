# cAdvisor

Tracks CPU, memory and network usage per container.

[Step-by-step installation guide](INSTALL.md)

## Install and verify

Follow the [Compose deployment steps](../../README.md#deploy-or-update-a-compose-app) and review the settings from `.env.example` for this Pi.

This module needs elevated host access. Deploy it with approval from the Pi administrator. Check the Docker data directory with `docker info --format '{{.DockerRootDir}}'`. Open the local web port through an SSH tunnel and confirm that running containers appear.

## Update

Follow the [Compose update steps](../../README.md#deploy-or-update-a-compose-app) and repeat the verification above. [Official documentation](https://github.com/google/cadvisor)
