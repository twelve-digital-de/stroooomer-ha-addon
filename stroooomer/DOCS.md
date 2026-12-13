# stroooomer Home Assistant Add-on

`stroooomer` laeuft komplett lokal auf deinem Home Assistant Host (z. B. Raspberry Pi, HA Green/Yellow, NUC oder Proxmox) und liefert:

- **Live-Boersenstrompreise (EPEX DE-LU, 15-Minuten-Takt)** direkt in der Home Assistant Seitenleiste (funktioniert auch ueber Nabu Casa ohne Portfreigaben).
- **7-Tage-Preisprognose & interaktiver Ladeplaner** inkl. Mindest-Zeitfenstern am Stueck (z. B. 2 h fuer Waermepumpen).
- **Lokale Signal-API (`GET /api/web/signal`)** fuer wiederkehrende Schaltregeln (`daily_hours` oder `below_limit`) mit Block-Mittelwert-Ueberbrueckung und Taktschutz (`active_since`).
- **Offline-Puffer (`/data/prices-cache.json`):** Preise werden alle 10 Minuten lokal aktualisiert und persistent gespeichert. Fehlen gueltige Preise fuer die aktuelle Viertelstunde, antwortet `/api/web/signal` bewusst mit `HTTP 503`, damit Home Assistant sicher in den Normalbetrieb zurueckfaellt.

## Einrichtung in 3 Schritten

1. **Add-on starten** und **In Seitenleiste anzeigen** aktivieren.
2. In der Seitenleiste **stroooomer** oeffnen und oben den Tab **WP / Home Assistant** waehlen.
   - Das Ziel **HA-Add-on (lokal im LAN)** ist ueber Ingress automatisch vorgewaehlt (`http://170fc6ab-stroooomer:3030`).
   - Schaltmodus waehlen: **Guenstigste X Stunden pro Tag** (`daily_hours`) oder **Immer an unter Preislimit** (`below_limit`).
   - Mindest-Zeitfenster (z. B. `2 Stunden`), optionales/erforderliches Preislimit und deine Shelly-Entity-ID (z. B. `switch.wp_shelly`) eintragen.
3. Beide erzeugten YAML-Bloecke getrennt uebernehmen:
   - **Sensor-YAML** in deine `configuration.yaml` einfuegen und Home Assistant neu starten.
   - **Automation-YAML** unter **Einstellungen -> Automatisierungen -> Neue Automatisierung -> 3 Punkte -> Als YAML bearbeiten** einfuegen und speichern.

## Interner Hostname (ohne offenen LAN-Port)

Standardmaessig ist der Host-Port `3030/tcp` deaktiviert (`null`). Home Assistant Core erreicht das Add-on direkt ueber das interne Container-Netzwerk unter:

`http://170fc6ab-stroooomer:3030/api/web/signal`

## Sicherheitshinweis fuer Waermepumpen / Shelly

- Schliesse den Shelly bevorzugt als **SG-Ready Betriebszustand 3 (Verstaerkter Betrieb / Warmwasser-Boost)** an, statt die Hauptversorgung hart abzuschalten, damit Frostschutz und Grundheizung jederzeit erhalten bleiben.
- Die generierte Automation prueft alle 5 Minuten sowie bei Shelly-Reconnect den gewuenschten Schaltzustand und faellt nach 10 Minuten ohne gueltiges Signal automatisch in den sicheren Normalbetrieb zurueck.
