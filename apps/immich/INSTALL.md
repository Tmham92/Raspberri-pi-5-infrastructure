# Install and configure Immich

## 1. Check the Pi and storage

Check the [official resource requirements](https://docs.immich.app/install/requirements/) for the selected release. Use local Linux storage for PostgreSQL. Choose a media directory with enough capacity. If using an external media drive, verify its exact mount point with `findmnt --mountpoint /path/to/mount` and arrange startup to depend on that mount before deploying.

## 2. Download release files

On the Pi, create an empty local directory outside this repository. Select a release from the [official release page](https://github.com/immich-app/immich/releases). Replace `vX.Y.Z` with that exact tag.

```bash
mkdir -p "$HOME/immich-app"
cd "$HOME/immich-app"
umask 077
IMMICH_RELEASE='vX.Y.Z'
base="https://github.com/immich-app/immich/releases/download/$IMMICH_RELEASE"
test ! -e docker-compose.yml && test ! -e .env &&
curl -fL "$base/docker-compose.yml" -o docker-compose.yml &&
curl -fL "$base/example.env" -o .env
```

## 3. Configure the deployment

Edit `.env` locally. Set `IMMICH_VERSION` to the exact tag from step 2, `UPLOAD_LOCATION` to the chosen media directory and `DB_DATA_LOCATION` to the chosen local database directory. Generate a database password with `openssl rand -hex 24` and set `DB_PASSWORD` locally. Keep `.env` outside Git.

## 4. Start and configure Immich

```bash
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

Visit `http://PI_LAN_IP:2283` from the intended network and create the first administrator account. Set up the mobile client with the same server URL if you want phone backups.

## 5. Verify the installation

Upload a test photo, open it and download the original. Confirm that the storage location has space for growth. Set up a logical database backup and a separate media backup before relying on the instance.

[Official Compose installation guide](https://docs.immich.app/install/docker-compose/)
