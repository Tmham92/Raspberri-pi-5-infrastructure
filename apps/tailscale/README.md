# Tailscale

Geeft de beheerder privétoegang tot de Pi via een eigen tailnet. Als hostservice blijft Tailscale beschikbaar wanneer Docker niet draait.

## Installatie en controle

Installeer Tailscale op de Pi via de officiële Linux-handleiding. Gebruik daarna `sudo tailscale up` en rond de registratie af met het account van de beheerder. Controleer met `tailscale status` en test SSH vanaf een ander apparaat in hetzelfde tailnet. De gebruikelijke SSH-dienst van Raspberry Pi OS moet daarvoor actief zijn. Leg de gewenste toegang per Pi vast. [Officiële Linux-handleiding](https://tailscale.com/download/linux)

## Bijwerken

Werk het pakket via de pakketbeheerder bij en controleer opnieuw de verbinding. Bewaar de node-identiteit lokaal en registreer iedere nieuwe Pi afzonderlijk.
