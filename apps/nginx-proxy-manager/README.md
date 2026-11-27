# Nginx Proxy Manager

Publiceert of routeert webdiensten via een reverse proxy en beheert TLS-certificaten.

## Installatie en controle

Gebruik de [Compose-stappen](../../README.md#compose-app-installeren-of-bijwerken). Pas de variabelen uit `.env.example` per Pi aan.

Open de beheerinterface via een SSH-tunnel naar poort 81 en voltooi de eerste aanmelding. Stel `PROXY_BIND` pas in op het vaste LAN-adres zodra de proxy bereikbaar moet zijn. Kies een backendadres dat vanuit de container bereikbaar is. Controleer met een testhost of de proxy en TLS werken. DNS en eventuele portforwarding worden per locatie beheerd.

## Bijwerken

Volg de [updateprocedure](../../README.md#compose-app-installeren-of-bijwerken) en herhaal de functionele controle. [Officiële documentatie](https://nginxproxymanager.com/setup/)
