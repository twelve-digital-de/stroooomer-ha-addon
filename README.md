# stroooomer Home Assistant Add-on

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ftwelve-digital-de%2Fstroooomer-ha-addon)

Lokales Home Assistant Add-on fuer **stroooomer**: DE-LU EPEX Day-Ahead-Boersenstrompreise im 15-Minuten-Takt, 7-Tage-Prognose, Ladeplaner und Waermepumpen-Schaltsignal fuer Shelly / SG-Ready - **komplett ohne `configuration.yaml` und 100 % vom Tablet aus bedienbar**.

- **Direkt-Push an Home Assistant (`homeassistant_api: true`):** Erzeugt `binary_sensor.stroooomer_wp_freigabe`, `sensor.stroooomer_wp_status` und `sensor.stroooomer_boersenpreis` (ct/kWh) automatisch.
- **72-h-EMS-Cockpit & Brutto-Endpreis (v0.4.0):** 7 synchronisierte SVG-Panels im Dark-Grafana/EOS-Stil (Entscheidungs-Swimlanes, 5-Tage-kWh & Live-LED-Watt-Meter, Brutto-/Netto-Strompreis, Last & Solcast-PV-Prognose, Batterie-SoC & Shadow-Vorschau, Temperaturen, WP Ist vs. Plan) mit automatischer HA-Sensor-Erkennung.
- **Live Switch-Picklist & gemerkte Werte (v0.3.x):** Waehle deine `switch.*`-Schalter direkt aus Home Assistant im UI aus, speichere WP-Regel und Ladeplaner-Werte dauerhaft im Add-on (`/data/ha-ui-prefs.json`) und aktiviere Aenderungen sofort ohne Neustart.
- **Architekturen:** `aarch64` (Raspberry Pi 3/4/5 64-Bit, HA Green/Yellow), `armv7` (Raspberry Pi 32-Bit) und `amd64` (NUC, Proxmox, x86).
- **Ingress & Nabu Casa:** Alle 4 Ansichten erscheinen direkt in der Home Assistant Seitenleiste ohne Router-Portfreigabe.
- **Offline-Resilienz:** Lokaler Preis-Cache in `/data/prices-cache.json` (bis zu 48 h Puffer), Fail-Safe `unavailable` / `HTTP 503` und individueller Taktschutz pro Shelly Plug.

## Installation im Home Assistant Add-on-Store

1. Klicke oben auf **Add Repository to Home Assistant** oder fuege in Home Assistant unter **Einstellungen -> Add-ons -> Add-on-Store -> Menue oben rechts (3 Punkte) -> Repositories** diese URL hinzu:
   ```text
   https://github.com/twelve-digital-de/stroooomer-ha-addon
   ```
2. **stroooomer** installieren, **Starten** und **In Seitenleiste anzeigen** aktivieren.
3. In der Seitenleiste **stroooomer -> WP / Home Assistant** oeffnen, Shelly-Schalter in der Picklist ankreuzen, Regel mit **Fuer Home Assistant aktivieren & speichern** sichern und die fertige **Shelly-Automation** einmalig im HA-Automations-Editor einfuegen.

## Lizenz

MIT License (c) 2026 Twelve Digital GmbH. Siehe [LICENSE](LICENSE).
Preisdaten: Bundesnetzagentur / SMARD.de ueber Energy-Charts, bei einem Ausfall direkt von SMARD.de (CC BY 4.0).
