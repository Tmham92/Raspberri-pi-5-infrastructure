# Home Assistant

Verbindt slimme apparaten en verzorgt dashboards en automatiseringen.

## Installatie en controle

Gebruik de [Compose-stappen](../../README.md#compose-app-installeren-of-bijwerken). Pas de variabelen uit `.env.example` per Pi aan.

Deze template gebruikt Home Assistant Container en hostnetwerk voor lokale ontdekking. Open poort 8123 alleen voor het gewenste netwerk. Rond onboarding af en test één integratie. Voeg eventuele USB-apparaten en D-Bus expliciet toe volgens de officiële handleiding. Bewaar native back-ups en de herstelsleutel buiten Git.

## Bijwerken

Volg de [updateprocedure](../../README.md#compose-app-installeren-of-bijwerken) en herhaal de functionele controle. [Officiële documentatie](https://www.home-assistant.io/installation/raspberrypi-other/)
