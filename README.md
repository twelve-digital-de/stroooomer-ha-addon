# stroooomer Home Assistant Add-on

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ftwelve-digital-de%2Fstroooomer-ha-addon)

Lokales Home Assistant Add-on fuer **stroooomer**: DE-LU EPEX Day-Ahead-Boersenstrompreise im 15-Minuten-Takt, 7-Tage-Prognose, Ladeplaner und Waermepumpen-Schaltsignal fuer Shelly / SG-Ready.

- **Architekturen:** `aarch64` (Raspberry Pi 3/4/5 64-Bit, HA Green/Yellow), `armv7` (Raspberry Pi 32-Bit) und `amd64` (NUC, Proxmox, x86).
- **Ingress & Nabu Casa:** Erscheint direkt in der Home Assistant Seitenleiste ohne Router-Portfreigabe.
- **Offline-Resilienz:** Lokaler Preis-Cache in `/data/prices-cache.json` (bis zu 48 h Puffer) und Fail-Safe `HTTP 503` bei abgelaufenen Preisen.
- **Keine Cloud-Abhaengigkeit fuer die Steuerung:** Home Assistant pollt direkt lokal gegen `http://170fc6ab-stroooomer:3030/api/web/signal`.

## Installation im Home Assistant Add-on-Store

1. Klicke oben auf **Add Repository to Home Assistant** oder fuege in Home Assistant unter **Einstellungen -> Add-ons -> Add-on-Store -> Menue oben rechts (3 Punkte) -> Repositories** diese URL hinzu:
   ```text
   https://github.com/twelve-digital-de/stroooomer-ha-addon
   ```
2. **stroooomer** auswaehlen, **Installieren** klicken (zieht das vorgebaute Multi-Arch-Image direkt aus GHCR), **Starten** und **In Seitenleiste anzeigen** aktivieren.
3. In der Seitenleiste **stroooomer** oeffnen, Tab **WP / Home Assistant** waehlen, Regel konfigurieren und die fertigen YAML-Bloecke (Sensor + Shelly-Automation mit Offline-Fallback) uebernehmen.

## Lizenz

MIT License (c) 2026 Twelve Digital GmbH. Siehe [LICENSE](LICENSE).
Preisdaten: Bundesnetzagentur / SMARD.de ueber Energy-Charts (CC BY 4.0).
