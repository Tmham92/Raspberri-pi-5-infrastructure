# Immich

Backs up photos and videos and organizes them in a library.

[Step-by-step installation guide](INSTALL.md)

## Install and verify

Check the memory, CPU and storage requirements for the Pi. Download the Compose file and `example.env` from the same official Immich release into a dedicated directory. Follow the official guide to create `.env`, set a unique database password and pin `IMMICH_VERSION` to the chosen release. Set `DB_DATA_LOCATION` to local Linux storage and choose an `UPLOAD_LOCATION` with sufficient space. When using an external media drive, check that it is mounted before deployment and configure a mount dependency before enabling automatic startup. [Official installation guide](https://docs.immich.app/install/docker-compose/) · [Requirements](https://docs.immich.app/install/requirements/)

Run `docker compose config --quiet` from the release directory, then start Immich with `docker compose up -d`. Check `docker compose ps`, complete onboarding on port `2283` and test an upload and download.

## Update and restore

Follow the release upgrade instructions. Keep a logical PostgreSQL backup and a separate copy of the corresponding media. Verify both before updating. [Official upgrade guide](https://docs.immich.app/install/upgrading/)
