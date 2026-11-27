# Raspberry Pi-infrastructuurtoolkit

Een catalogus en installatietoolkit voor losse applicaties op 64-bit Raspberry Pi OS. Kies per Pi welke apps nodig zijn. De beheerder van die Pi bepaalt de accounts, adressen, opslag en toegang. Lacrima, PersonalWebsite en EPW Portal vallen buiten de toolkit.

| Applicatie | Gebruik |
|---|---|
| [AdGuard Home](apps/adguard-home/) | Filtert DNS-aanvragen voor apparaten op het lokale netwerk. |
| [Nginx Proxy Manager](apps/nginx-proxy-manager/) | Publiceert of routeert webdiensten via een reverse proxy en beheert TLS-certificaten. |
| [Home Assistant](apps/home-assistant/) | Verbindt slimme apparaten en verzorgt dashboards en automatiseringen. |
| [Glances](apps/glances/) | Toont hoststatistieken zoals CPU, geheugen en belasting. |
| [cAdvisor](apps/cadvisor/) | Meet het CPU-, geheugen- en netwerkgebruik van containers. |
| [Tailscale](apps/tailscale/) | Biedt privétoegang op afstand via het tailnet van de beheerder. |
| [Immich](apps/immich/) | Maakt back-ups van foto's en video's en beheert de fotobibliotheek. |

## Begin op een nieuwe Pi

1. Installeer Raspberry Pi OS 64-bit en regel voor de beheerder een eigen SSH-account.
2. Installeer Docker Engine en de Compose-plugin via de officiële Debian-instructies. Controleer daarna met `docker compose version` en `docker info`. De commando's in de apphandleidingen gaan uit van toegang tot Docker op de Pi. [Docker Engine op Debian](https://docs.docker.com/engine/install/debian/)
3. Zorg dat de beheerder toegang heeft tot deze private repository of geef een gecontroleerde export van de toolkit. Gebruik eigen GitHub-toegang en eigen accounts voor dienstregistraties.
4. Open de handleiding van de gewenste app en volg de app-specifieke controle. Start één app tegelijk.

## Compose-app installeren of bijwerken

Voer dit vanuit de gekozen map onder `apps/` uit. Bewerk `.env` vóór de eerste start en bewaar het bestand lokaal. Kies voor een herhaalbare uitrol per Pi een geteste imageversie of digest en leg die lokaal vast.

```bash
test -e .env || cp .env.example .env
docker compose config --quiet &&
docker compose pull &&
docker compose up -d &&
docker compose ps
```

Maak voor een update een herstelbare back-up van de applicatiegegevens en raadpleeg de release-instructies. Wijzig daarna de gekozen imageversie in `.env` en voer hetzelfde Compose-blok uit. Bij een update met databasemigratie kan rollback ook herstel van de bijbehorende gegevens vereisen.

Voor beheerinterfaces die alleen op de Pi bereikbaar zijn, kun je vanaf je eigen computer een SSH-tunnel openen. Vervang de poort en host door die uit de apphandleiding.

```bash
ssh -N -L 61208:127.0.0.1:61208 beheerder@pi-host
```

Open vervolgens `http://127.0.0.1:61208` op je computer. Docker-, app- en gebruikersgegevens blijven lokaal. Houd back-ups, credentials, sleutels, certificaatbestanden en productieconfiguraties buiten Git. Voor Tailscale en Immich gelden de stappen in hun eigen handleidingen.
