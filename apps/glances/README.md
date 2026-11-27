# Glances

Toont hoststatistieken zoals CPU, geheugen en belasting.

## Installatie en controle

Gebruik de [Compose-stappen](../../README.md#compose-app-installeren-of-bijwerken). Pas de variabelen uit `.env.example` per Pi aan.

Open poort 61208 met een SSH-tunnel. Controleer of het dashboard CPU en geheugen van de host toont. Deze configuratie geeft Glances geen toegang tot de Docker-socket. Gebruik cAdvisor voor containermetingen.

## Bijwerken

Volg de [updateprocedure](../../README.md#compose-app-installeren-of-bijwerken) en herhaal de functionele controle. [Officiële documentatie](https://github.com/nicolargo/glances)
