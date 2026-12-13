# Changelog

## 0.1.0

- Initiales Home Assistant Add-on Release fuer `aarch64`, `armv7` und `amd64`.
- Lokaler DE-LU EPEX Day-Ahead-Preisserver (15-Min-Takt) mit 7-Tage-Prognose, Ladeplaner (inkl. Mindest-Zeitfenster z. B. 2 h fuer Waermepumpen) und WP/Home-Assistant-Signal-API (`GET /api/web/signal`).
- Persistenter Offline-Cache unter `/data/prices-cache.json` (bis zu 48 h Puffer bei Internetausfall oder Neustart) und Fail-Safe HTTP 503 bei fehlenden/abgelaufenen Preisen.
- Home Assistant Ingress (`panel_icon: mdi:flash`) inkl. Fernzugriff ueber Nabu Casa ohne Portfreigaben.
