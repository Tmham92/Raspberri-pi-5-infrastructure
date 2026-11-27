# Immich

Maakt back-ups van foto's en video's en organiseert ze in een fotobibliotheek.

## Installatie en controle

Controleer de geheugen-, CPU- en opslagvereisten voor deze Pi. Gebruik de Compose-configuratie en `example.env` uit dezelfde officiële Immich-release in een aparte map op de Pi. Kies een unieke databasewachtwoordwaarde en pin `IMMICH_VERSION` op de gekozen release. Zet `DB_DATA_LOCATION` op lokale Linux-opslag en kies `UPLOAD_LOCATION` op opslag die voldoende ruimte heeft. Verifieer vóór de start dat een eventuele externe mediadisk echt gekoppeld is. Configureer ook opstartbeveiliging voordat je de stack automatisch laat starten met externe opslag. [Officiële installatie](https://docs.immich.app/install/docker-compose/) · [Vereisten](https://docs.immich.app/install/requirements/)

Voer in de map met de officiële bestanden `docker compose config --quiet` uit en start daarna met `docker compose up -d`. Controleer met `docker compose ps`, rond onboarding af via poort 2283 en test een upload en download.

## Bijwerken en herstellen

Volg de release-instructies. Bewaar een logische PostgreSQL-back-up en een afzonderlijke kopie van de bijbehorende media. Controleer beide voordat je de uitrol bijwerkt. [Officiële updateprocedure](https://docs.immich.app/install/upgrading/)
