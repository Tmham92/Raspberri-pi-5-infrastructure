# AdGuard Home

Filtert DNS-aanvragen voor apparaten op het lokale netwerk.

## Installatie en controle

Gebruik de [Compose-stappen](../../README.md#compose-app-installeren-of-bijwerken). Pas de variabelen uit `.env.example` per Pi aan.

Kies bij de wizard webpoort 3000 en DNS-poort 53. Controleer eerst of poort 53 vrij is. Stel `DNS_BIND` in op het vaste LAN-adres wanneer je DNS voor andere apparaten wilt aanbieden. Test één client voordat je DHCP of router-DNS wijzigt. Open de beheerinterface via een SSH-tunnel naar lokale poort 3000.

## Bijwerken

Volg de [updateprocedure](../../README.md#compose-app-installeren-of-bijwerken) en herhaal de functionele controle. [Officiële documentatie](https://github.com/AdguardTeam/AdGuardHome/wiki/Docker)
