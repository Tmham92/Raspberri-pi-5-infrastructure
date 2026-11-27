# cAdvisor

Meet het CPU-, geheugen- en netwerkgebruik van containers.

## Installatie en controle

Gebruik de [Compose-stappen](../../README.md#compose-app-installeren-of-bijwerken). Pas de variabelen uit `.env.example` per Pi aan.

Deze module vereist ruime hosttoegang. Gebruik hem op een Pi waarvan de beheerder die toegang heeft goedgekeurd. Controleer het Docker-datapad met `docker info --format '{{.DockerRootDir}}'`. Open de lokale poort via een SSH-tunnel en controleer of de actieve containers zichtbaar zijn.

## Bijwerken

Volg de [updateprocedure](../../README.md#compose-app-installeren-of-bijwerken) en herhaal de functionele controle. [Officiële documentatie](https://github.com/google/cadvisor)
