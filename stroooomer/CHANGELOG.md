# Changelog

## 0.27.13

- **Your own house in the overview (`ha_house.go`, `house.js`):** Instead of the sample house, Kilowert can now show yours. Choose "Dein Haus statt Musterhaus" on the picture or under "Tarif & Akku". Our server builds a 3D model from public geodata, your browser draws it, and the picture stays in your Home Assistant. Only available for homes in Germany.
- **Your location:** Kilowert asks for this separately. Only when you click "Standort senden und Haus bauen", the location goes to our server once, rounded to about 1 m. The model is deleted after 7 days, the downloaded geodata after 14 days.
- **Casa:** If the Casa add-on on the same Home Assistant offers a picture of your home, Kilowert uses it by itself. A picture you uploaded always comes first.
- **Energy points:** Solar, house, battery and grid now sit where they belong on your house.

## 0.27.12

- **Thermostat rules with a time (`rules.go`):** "Um 22:00 Uhr das Thermostat Bad auf 18 Grad stellen" now becomes a rule for 18 °C at 22:00. Before, Kilowert took the hour as the temperature when the sentence had no comma. "18 °C" and "um 22 Uhr" are understood as well. Please check existing thermostat rules that you created from such a sentence. All other sentences are read as before.

## 0.27.11

- **Fixed electricity price (`ha_fixed_tariff.go`):** Under "Tarif & Akku" you can now choose between a dynamic tariff and a fixed price and enter what you pay per kWh including tax. Costs, savings, the charging plan, the heat balance and the comparison with gas then use your price.
- **Heat pump with a fixed price (`ha_release_plan.go`):** The heat pump runs when most of your own solar power is left over. Without a solar system or with a price limit it follows the exchange prices as before. After a change between the two kinds of tariff the new running times start the next day.
- **Battery with a fixed price:** Kilowert no longer plans to charge the battery from the grid, except when you start a boost.
- **Balance with a fixed price:** It shows what you really paid and what the same consumption would have cost with a dynamic tariff.
- **Sensors stay the same:** `sensor.stroooomer_boersenpreis` is still the exchange price. With a dynamic tariff the running times do not change.
- **Forms (`cockpit.js`, `bilanz.js`):** Unsaved entries under "Tarif & Akku" and § 14a are no longer overwritten when the page refreshes itself.

## 0.27.10

- **New tab "Solar" (`solar.js`, `ha_pv_history.go`):** One chart that compares the solar forecast with reality: the yield per day for the last 30 days and the next 6 days. Choose a day to see its hours. The forecast for past days is recalculated from the weather forecasts of that time, without the measurements of those days. It needs the rounded location, see "Tarif & Akku".

## 0.27.9

- **See and choose your sensors (`sensors.js`, `ha_sensors.go`):** "Tarif & Akku" now shows which Home Assistant sensor Kilowert uses for solar power, grid, house, battery power and battery charge, with its current value. "Überschreiben" lets you pick another one, for grid and battery also with the opposite sign. "Automatisch" goes back to the automatic choice.
- **Zendure SolarFlow batteries are recognised (`ha_cockpit.go`):** Kilowert now finds the charge level and the power of Zendure batteries. Zendure counts discharging as positive, Kilowert turns that around, so charging and discharging are no longer mixed up.
- **SMA inverters:** The inverter's "Grid Power" is its own output and is no longer shown as the power from the grid. A sensor named "Netto Netzbezug" is used for the grid instead.
- **Homes with several solar systems:** A sensor named "PV Gesamt" now counts as the total solar power and is preferred over a single inverter. A sensor named "Hausverbrauch" is used for the house when there is no better one.

## 0.27.8

- **Your location stays home until you decide (`location.js`, `ha_location.go`):** Kilowert now asks once whether it may use the location from Home Assistant. You can share it rounded to about 2 km with Open-Meteo and Bright Sky (PV forecast, weather warnings), also exactly with the geodata service of North Rhine-Westphalia (aerial image, shadow map), or not at all. Change it any time under "Tarif & Akku". If Kilowert already used your location before this update, everything keeps working until you answer.
- **No assumed roof (`modules.go`, `pv_shading.js`):** New households no longer see an east/west roof with 38 degrees and advice based on it. Roof planes appear once you enter them, they are measured, or Kilowert has learned them from your yield. Homes without a solar system get a short note instead.
- **Roof form:** Entries are no longer lost when the page refreshes itself.
- **Prices:** Today's prices stay available when the new week is not published yet at SMARD, and SMARD also steps in when Energy-Charts has no price for the current quarter hour.

## 0.27.7

- **Fix: detail views are no longer cut off on tablets and phones (`preview.css`):** Below 1180 px width, for example on an iPad with the Home Assistant sidebar open, every detail view of the New View (shadow map, prices, storage, schedule, money, hub) ended after a few lines. They now show their full content.
- **Fix: controls stay inside their cards on phones (`app.css`):** The grid operator selection for § 14a and the presence switches were cut off on the right.

## 0.27.6

- **Second price source (`smard.go`):** When Energy-Charts is down, Kilowert now loads the same DE-LU prices directly from SMARD (Bundesnetzagentur). This covers the current prices, the 7-day forecast and the yearly prices of the roof calculator. Energy-Charts has been unavailable since 24 December 2026.
- **Forecast after a restart:** The 7-day forecast no longer goes missing when the add-on restarts during an Energy-Charts outage.

## 0.27.5

- **The charging planner keeps your saved settings (`app.js`):** Opening the planner no longer overwrites the settings saved in the add-on with default values. Only plans you submit yourself are saved. If the saved settings arrive late, the plan is calculated again with them.
- **Clearer planner errors (`app.js`):** After an error, the previous plan is no longer shown next to the message.
- **New website address:** Links to the imprint, the privacy policy and the website now point to `kilowert.twelve-digital.de`.

## 0.27.4

- **Natural-language "Neue Szene & Wenn-Dann-Regel" UX, Speech Input & Haus 3D Handoff (`rules.js`, `index.html`, `search.js`):** Reframed `Zentrale -> Regeln` directly around *"Bitte erzähle uns, was du unter welchen Bedingungen steuern möchtest"* with a multiline input, quick examples, browser Web Speech dictation (`de-DE`), and automatic same-origin handoff from Haus 3D `Neue Szene / Regel` (`localStorage.kilowert_rule_handoff` / `?prompt=...`) that opens `Zentrale -> Regeln` and immediately drafts the rule via Kilowert KI.

## 0.27.3

- **Two-phase appliance "Done" notifications (`learner.go`, `ha_homehub.go`):** Upgraded Kilowert's generated `kilowert_fertig_*` Home Assistant automations (both 1-click plug notifications and learned cycle proposals) to a two-phase `wait_for_trigger` flow: phase 1 requires a genuine active cycle (`> max(25 W, 3x idle)` for 3 minutes) before phase 2 waits for idle power (`< belowW` for `forMin` minutes, 8 h timeout). Prevents false "done" push alerts during delay-timer standby or brief power-on spikes when pre-cycle standby matches post-cycle standby.

## 0.27.2

- **Fix: remove dark-theme text bleed on New View DWD pill and WP mismatch label (`preview.css`):** Removed `html[data-theme="dark"]` overrides for `.kw-d-dwd-pill` and `.kw-d-wp-mismatch` so both badges always keep high-contrast dark typography on the light frosted New View surface even when Home Assistant or the browser runs in Dark Mode.

## 0.27.1

- **Fix: repair cockpit WP chart rendering (`cockpit.js`):** Fixed a variable name typo (`data.live` -> `d.live`) inside `renderWPChart(d)` introduced in `v0.26.0` that threw inside `renderAll()`, causing the catch handler to clear the New View header status (`Markt · --:--`), weather subtitle (`Live-Daten werden geladen ...`), and right sidebar (`Solarertrag`, `Hausverbrauch`, `Autarkie`). Also logs caught cockpit render errors via `console.error`.

## 0.27.0

- **Hosted Kilowert AI Rule Assistant (Abo / Pilot mode, no BYOK required):** `Zentrale -> Regeln -> KI-Assistent` now defaults to the hosted Kilowert Cloud AI service (`POST /api/v1/rule-draft`) authenticated with a per-customer Pilot/Subscription credential (`Kunden-ID` + write-only `0600` `Zugangs-Code`), keeping provider keys strictly server-side with per-customer daily rate limits and local defense-in-depth entity allowlist validation. Local Ollama and custom OpenAI-compatible endpoints remain available under *Erweitert*.

## 0.26.1

- **Fix: register `/rules.js` asset route & enforce strict domain filtering in offline rule parser:** Serves `rules.js` cleanly over Ingress so `Zentrale -> Regeln` renders immediately, and ensures `climate_heating` triggers only match real `climate.*` thermostats (prompting dropdown selection instead of mis-binding switches whose name contains "Heizkörper").

## 0.26.0

- **Separate Heat-Pump Plan vs. Actual Status (`WP Plan` vs. `Ist`):** Kilowert now tracks and displays planned heat-pump release (`wp_plan_active`) separately from actual live switch/power state (`wp_actual_active`) across the Hero Banner, Cockpit live pills, WP chart badge, and New View `Wärme` tile. Automatically detects when the Home Assistant heat-pump switching automation is paused (`wp_automation_paused`) and highlights any Plan/Actual mismatch in amber.
- **Custom Wenn-Dann Rule Builder (`Zentrale -> Regeln`):** Create, edit, pause, test, and delete simple event-driven rules as native Home Assistant automations (`mode: restart`) using a clean 4-part form (`WENN`, optional `UND`, `DANN`, optional `DANACH` auto-revert delay such as turning a radiator fan off 10 minutes after `hvac_action: heating` ends). Safety-critical energy, heating, cooling, and network devices remain strictly protected from target selection.
- **Natural-Language Rule Draft Assistant (Offline Parser + Optional 12D Bifrost / Ollama AI Connector):** Describe a rule in a single German sentence to prefill all 4 form fields for review before saving. Works 100 % locally offline by default and optionally connects to any OpenAI-compatible endpoint (including 12D Bifrost via `x-bf-vk` / Bearer or local Ollama) with write-only `0600` key storage in `/data/ha-ai-config.json` and strict allowlist validation.

## 0.25.1

- **Fix: populate all 16 German VNB § 14a presets cleanly in the dropdown (`bilanz.js`):** Fixed a formatter typo (`fmtNum` -> `fmt`) that prevented the VNB selector in `Steuerung -> Netzzeiten` and `Bilanz -> Tarife` from displaying all 16 German grid operators and selecting the PLZ lookup result.

## 0.25.0

- **Automatic PV module roof-side sync with Haus 3D & in-app Ost/West switcher (`PV-Modul-Optimierung`):** Kilowert now reads redacted PV optimizer bindings (`sensor.haus_3d_pv_modules`) published by Haus 3D via Home Assistant Core, automatically placing every mapped optimizer on its exact East/West roof plane with its 3D label, caching bindings across restarts, flagging duplicate sensor assignments, filtering unbound 0 W phantom entities, and adding one-click `-> Ost` / `-> West` buttons directly on every module row.
- **Germany-wide PLZ to § 14a EnWG VNB lookup (`Steuerung -> Netzzeiten` & `Bilanz -> Tarife`):** Expanded built-in § 14a Module 1 + Module 3 presets from 4 to 16 major German grid operators (Westnetz, Bayernwerk, Netze BW, E.DIS, SH Netz, Avacon, EWE NETZ, Stromnetz Berlin, Stromnetz Hamburg, Syna, MITNETZ, SachsenNetze, TEN, RheinNetz, N-ERGIE, LEW) and added a 5-digit postal-code finder (`GET /api/web/enwg14a-plz`) that auto-selects the matching regional VNB profile.
- **Official DWD weather warnings (`GET /api/web/dwd-alerts`, `Zentrale -> Hinweise`, New View & Global Search):** Fetches active German Weather Service (DWD) alerts via the free Bright Sky Open Data API (no API key, rounded coordinates) with actionable house tips (retract awnings on storm/wind, check roof windows on hail/heavy rain, frost/snow hints for heat pumps and PV), surfaced directly in `Zentrale -> Hinweise`, as a clickable live pill in `Energie heute`, and via Global Search.
- **Clearer PV expansion recommendation (`c) Erweitern`):** Explicitly clarifies that `+N Module` is an irradiance/inverter guideline for the higher-yielding orientation and advises checking available physical roof, garage, or carport space on site.

## 0.24.0

- **Global search (`Suche` in top bar, `/` or `Cmd/Ctrl+K`, New View & Pro View):** Instantly search across PV roof planes (pitch/azimuth), settings & parameters (battery capacity, tariff, COP, base fees, push), presence routines & devices, batteries & forecast todos, integrations, and live Home Assistant sensors/entities. Matching items display live values directly in the list and jump straight to the relevant editor or readout.
- **LiDAR roof geometry & symmetric gable coupling for PV calibration:** PV self-calibration now uses detected 1m LiDAR roof planes (median roof pitch and azimuth, avoiding ridge/eaves bias) and enforces symmetric gable coupling (`WestAz = EastAz + 180 deg`, matching pitch) so morning/afternoon shading cannot distort roof angles.
- **Optional editable PV roof orientation & pitch (`PV-Modul-Optimierung`):** Roof azimuth and tilt now display their source (`NRW-LiDAR 3D`, `Symmetrisch gelernt`, or `Manuell`) and can optionally be edited (symmetric gable or independent East/West slopes) with one-click recalibration and automatic reset.

## 0.23.3

- **Fix: stable automatic battery capacity estimation:** Estimates usable battery capacity strictly from contiguous single-direction charge or discharge segments (`>= 18 %` SoC swing, `>= 1.5 kWh`, efficiency-corrected median) instead of dividing net energy by small net SoC deltas across mixed charge/discharge windows. Prevents inflated capacity readings (e.g. 2x-2.5x) from triggering premature heat-pump releases via battery reach.
- **Fix: harden arrival routines against GPS zone drift & brief reconnects:** Arrival routines (`Zentrale -> Anwesenheit`) now strictly trigger on `from: "not_home"` to `to: "home"` and require at least 3 minutes of prior absence, preventing false triggers from overlapping Home Assistant zones, `unavailable -> home` reconnects, or brief GPS jitter.
- **Fix: delayed cost counter sorting & sensor matching:** Sorts hourly records before spreading delayed cost counter steps and ignores apparent/feels-like temperature sensors when selecting winter garden air temperature.

## 0.23.2

- **Fix: learned heat pump power** also works when further switches without a power sensor follow the release, for example a fan. The cockpit shows the learned value.
- **Fix: yearly cost of the base load** was too high for homes with solar and battery. An hour now only counts as bought to the extent that power really came from the grid.
- Better choice of the winter garden temperature sensor when several exist.

## 0.23.1

- **More accurate consumption forecast:** Kilowert now learns how much power the heat pumps really draw while they are released, instead of assuming half of their rated power. Battery plan and cockpit use the learned value. The switching rules of the heat pumps do not change.
- **Forecast quality:** once the learned value is in use, consumption is judged from scratch. The first result appears after five days.
- **Realistic yearly cost of the base load:** the estimate now covers the whole year including summer months on solar power, and uses the measured grid cost where no price sensor data exists. The card shows how many months it is based on; an amount appears from three known months.
- **New COP option `Auto (Keller + Wintergarten)`** for heat pumps that draw air from both rooms. It appears when a temperature sensor in the winter garden exists. Existing settings stay as they are.

## 0.23.0

- **Local Long-Term Insights (`Zentrale -> Verbrauch`):** Kilowert now records quarter-hour readings in the background and keeps them on the device (`/data`), independent of the Home Assistant recorder retention. No cloud, no extra configuration.
  - **Base load:** Shows what runs around the clock, its yearly cost and lasting increases. Heat pump consumption is excluded.
  - **PV watch:** Compares the measured yield with the weather-adjusted expectation, and reports a weak string, an outage or a sensor without data. Snow days are excluded.
  - **Forecast quality:** Shows how far the PV and consumption forecasts were off, compared with simply assuming "tomorrow like today".
- **Heat pump COP with cellar air:** New option `Auto (Kellerluft)` for heat pumps that draw their air from the cellar. Existing settings stay unchanged.
- **Appliance savings** use the actual prices of your runs instead of a flat 11 ct/kWh difference.
- **Balance** shows feed-in energy and revenue when Home Assistant has an export counter.
- **Battery health (SoH)** appears in the inverter test when the inverter reports it.
- **Fix:** Saving and testing the inverter settings always failed with HTTP 403.

## 0.22.5

- **Full Home Assistant Config-Flow Error Translations & Placeholder Details for In-App Pairing (e.g. Reolink `password_incompatible`):**
  - Fetches and caches Home Assistant's official German config-flow translations (`frontend/get_translations`) per integration and substitutes all `description_placeholders` (such as Reolink's exact allowed `{special_chars}` list, `{username}`/`{userlevel}` for `not_admin`, firmware versions for `update_needed`, and `{error}` details) instead of showing raw error codes.
  - Adds rich German fallback messages for Reolink (`password_incompatible`, `not_admin`, `account_device`, `update_needed`, `api_error`) and a proactive hint in the Reolink pairing step about local credentials and Reolink's special-character restriction (such as `&`).
  - Highlights offending form inputs in red (`.is-invalid`), preserves non-password inputs across validation retries, and stops trimming leading/trailing spaces from password fields.

## 0.22.4

- **Support Smart Plugs (`switch.*`) & Home Assistant `device_id` Targets in Presence Routines:** Allows selecting both lights (`light.*`) and non-appliance smart lamp plugs (`switch.*`, e.g. LIVISI Zwischenstecker) directly in `Zentrale -> Anwesenheit`, and resolves HA automations targeting a `device_id` via the device/entity registry so the exact device name and preselected target appear directly on the routine card.

## 0.22.3

- **View, Edit, Pause, Test & Delete Presence Routines Directly Inside Kilowert (`Zentrale -> Anwesenheit`):**
  - Reads the live Home Assistant automation configuration (`GET /api/config/automation/config/<id>`) for active presence routines and displays exact trigger, time-of-day condition, target light/action, active/paused status, and last-triggered timestamp directly on the card.
  - Adds direct inline editing (`Ändern`) to switch the target light, choose between **`Nach Sonnenuntergang`**, custom **`Zeitfenster (von-bis)`** (`HH:MM`), or **`Immer bei Ankunft`**, and customize the away delay (`1..30 min`).
  - Adds 1-click **`Pausieren` / `Aktivieren`** (`automation.turn_off` / `turn_on`), **`Testen`** (`automation.trigger`), and 2-tap **`Löschen`** (`DELETE /api/config/automation/config/<id>` + reload) so users never need to leave Kilowert to manage arrival/departure automations.

## 0.22.2

- **Done (with 24h Auto-Return Check), Due-Date Snooze & Permanent Ignore on Every Todo (`Zentrale -> Vorausschau`):**
  - Adds direct **`Erledigt (Gewechselt)`** support on battery todos (including Netatmo thermostats/sensors), recording the learned battery cycle, syncing Home Assistant `Battery Notes` (`button.press`), and placing a 24-hour grace check so any item still reporting low after 24 hours automatically returns.
  - Adds an inline **`Später erinnern`** picker on every todo card with 1-click presets (`24 h`, `1 Woche`, `4 Wochen`, `8 Wochen`, `Frühling (01.04.)`), a custom due-date picker (`<input type="date">`), and **`Dauerhaft ignorieren`**. Snoozed and ignored items are excluded from active counts and opt-in pushes until their reminder date arrives.
  - Groups all snoozed, ignored, and 24h-grace items cleanly in a collapsed **`Zurückgestellt & Ignoriert (N)`** section at the bottom with 1-click **`Wieder aktivieren`**.
  - Refines battery urgency classification so sensors with `> 15 %` and `> 1` day remaining (such as `30 %` / `4.5 d`) appear in their accurate time bucket instead of `Jetzt fällig`.

## 0.22.1

- **Fix Inverted Battery Flow Direction, Disconnected Wire Endpoints & Missing PV-to-House Branch in `Neue Ansicht`:** Replaces reverse-flag wire animations with canonical `Source -> Target` polylines anchored directly to the exact `PV`, `Speicher`, `Haus`, and `Netz` pin centers, adds unmistakable directional midpoint chevron arrowheads on every active flow, adds the direct `PV -> Haus` branch, unifies the `15 W` deadband across pins/rows/wires, and displays live `kW` directly on the active `Speicher` pin.
- **Today's Battery Grid vs. PV Charge Breakdown (`Speicher` Tile & `GET /api/web/cockpit`):** Splits today's battery charging energy into Grid AC charge vs. PV charge (`Heute +X,X (Netz/PV) · -Y,Y kWh`) so daily grid import vs. house load balances transparently, and fixes simultaneous PV + Grid battery charging display in `Solarstrom`.
- **Compact Signal-Builder Button (`Zentrale -> Vorausschau`):** Keeps `+ Eigenes Signal anlernen` compact inline next to the time-horizon filter pills.

## 0.22.0

- **Toggleable Predictive Todos & Custom Signal Patterns (`Zentrale -> Vorausschau`):** Automatically tracks humidifiers/evaporators with mist-level weighted runtime learning (`wassertank_angehoben -> wasserstand_niedrig`), printer toner/ink cartridges (with automatic slot disambiguation), soil moisture and rainwater cistern sensors, plus upcoming battery replacements in one unified timeline grouped by `Jetzt / < 6 h`, `24 h`, `72 h`, `7 Tage`, and `30 Tage`. Includes an inline **"+ Eigenes Signal anlernen"** pattern builder (templates for plants, tanks, cisterns, consumables, and intervals), 1-click cycle reset, per-signal pause toggles, persistent local learning in `/data/hub-state.json`, and opt-in push notifications.
- **Toggleable Presence, Daytime Arrival Routines & Opt-In "Abgemeldet"-Wächter (`Zentrale -> Anwesenheit`):** Tracks Home Assistant `device_tracker.*` (GPS & FRITZ!Box router WLAN) and `person.*` entities with smart role tagging (`Bewohner`, `Putzhilfe / Nachbar`, `Gast`, `Ignorieren`; tablets/infrastructure auto-ignored so they never block away detection), recurring visitor pattern learning (suggests marking frequent weekday guests as trusted), and 1-click Home Assistant arrival/away automations (sunset light on arrival, all-away notice, trusted-visitor notice). Includes an explicitly opt-in (default OFF) **"Abgemeldet-Wächter"** combining unknown WLAN logins, unexpected light/switch activity, unexplained residual power spikes, and cameras/motion/door sensors (automatically paused when a trusted visitor is home) plus a transparent FRITZ!Box coverage check.
- **Module Switches (`POST /api/web/hub/toggles`):** Every module (`Vorausschau`, `Todo-Push`, `Anwesenheit`, `Abgemeldet-Wächter`, `Alarm-Push`) can be turned ON or OFF independently at any time.

## 0.21.1

- **Exclude Virtual Home/Hub Containers from Zero-Entity Warnings & Prioritize Pairable Cards:** Filters out virtual parent/home containers (such as Netatmo `Home` / Hue `Room` containers with child devices) from zero-entity diagnostics so only genuine affected devices like Tuya `Fingerbot Touch` and `Water sensor` are flagged, and sorts directly pairable onboarding cards (like `"Shelly per IP verbinden"`) ahead of non-pairable recommendations.

## 0.21.0

- **Tuya / Local Tuya Integration & Zero-Entity Device Diagnostics (`Zentrale -> Geräte`):** Surfaces `Tuya`, `Local Tuya`, `Tuya Local`, `Xtended Tuya`, and `VeSync` in the Hauszentrale device inventory, warns about duplicate Tuya accounts, and inspects the Home Assistant device & entity registries over WebSocket to surface physical devices that currently expose `0` entities (such as Tuya `Fingerbot Touch` or `Water sensor`) with clear Local Tuya / Xtended Tuya recovery instructions.
- **More Resilient Shelly LAN Scanner & Direct Manual IP Pairing:** Increases the local LAN dial timeout (`500 ms`, `6.5 s` budget) to better reach Shelly smart plugs behind appliances or WiFi repeaters, and always provides a direct `"Shelly per IP verbinden"` card in `Auto-Discovery & Direkt-Koppeln` so new plugs (e.g. a dishwasher plug) can be paired in seconds via their local IP without leaving Kilowert.

## 0.20.1

- **Exact `Battery Notes` Deduplication & Room Labels:** Merges `Battery Notes` `*_battery_plus_low` alerts and HA collision-suffixed `*_batterie_2` sensors into their single physical device card (eliminating duplicate Wind/thermostat cards), disambiguates generic names with their room prefix (e.g. `Heizkörperthermostat 1 (Zimmer Muster)`), and formats German decimal commas in runtime explanations.

## 0.20.0

- **Battery Runtime Monitor & Vacation Check (`Zentrale -> Batterien`):** Consolidates native Home Assistant battery sensors and `Battery Notes` helpers (`Batterie`, `Batterie+`, `Batterie fast leer`, `Batterie-Typ`, `Letzter Batteriewechsel`, `Batterie ersetzt`) into one clear device card per household device while excluding house PV storage, mobile devices, and auto-docking vacuums.
- **Persistent Local Learning Across HA Recorder Purges:** Tracks battery percentage readings and completed swap cycles locally in `/data/hub-state.json`, estimating remaining days from measured `%/day` drain slopes, learned swap averages per battery product/brand (e.g. `Eneloop Pro` vs. `Varta Alkaline`), and category baselines.
- **Vacation Check (`Urlaubs-Check`) & Cell Shopping List:** Pick `7 / 14 / 21 / 30` or any custom number of vacation days to see exactly which devices will not survive the trip, paired with an aggregated cell list grouped by battery type (e.g. `4× AA`, `4× AAA`, `3× AA`).
- **Radiator Thermostat Fail-Open Risk (`Durchheiz-Risiko`) & HA Sync:** Highlights radiator thermostats that open their valves when depleted, lets you record battery swaps in 1 tap (automatically triggering `Battery Notes` `button.press` in Home Assistant), and lets you tag the installed battery brand/chemistry or an optional custom day baseline directly inline.

## 0.19.0

- **Persistent 3D-Stage Subview Overlays in `Neue Ansicht`:** Keeps the 3D house stage, the 4 bottom live metric tiles (`Strompreis`, `Speicher`, `Solarstrom`, `Wärme`), and the right `Tag | Woche | Monat | Jahr` sidebar permanently visible in `Neue Ansicht`. Opening `Preise`, `Speicher`, `Zeitplan`, `Geld`, `Zentrale`, `Alle Ansichten`, `Solarstrom & Ausspeichern`, or any 72-hour chart now renders smoothly inside the 3D stage right over the zoomed and softened 3D house watermark, with a pinned header and `Zum Haus` back pill (plus `Escape` and tile toggle support).
- **Designstudie Micro-Animations:** Adds smooth 3D house zoom and opacity morph transitions (`scale(1.34)` watermark), smooth pin and control crossfades, double-layer pulsing energy flow wires scaled to power flow, stemmed dark frosted pin tooltips with active pulse halos, staggered `Alle Ansichten` glass cards, active orange tile rings with rotating expand arrows, and full `prefers-reduced-motion` support.
- **Clean Info Icon (`i`) Instead of Bottom Footer:** Hides the bottom footer bar in `Neue Ansicht` for an edge-to-edge single-screen layout and adds a circular `(i)` info button in the top-right header that opens the live Datenstand, SMARD/Energy-Charts CC BY 4.0 attribution, and legal links over the 3D stage.

## 0.18.1

- **Fix Dark-Mode Variable Bleed in `Neue Ansicht`:** Resets all Kilowert theme CSS custom properties cleanly to the sunlit light-glass palette inside `body.kw-preview`, fixing dark boxes, dark charts, and low-contrast headings across `Zentrale`, `Preise`, `Speicher`, `Zeitplan`, and `Geld` whenever classic dark mode (`kilowert_theme = "dark"`) was saved.
- **Clarify Remote Mobile Push & Polish Notification Rows (`Zentrale`):** Adds a clear note explaining that Home Assistant `mobile_app` push notifications work worldwide over cellular/remote WiFi (via Apple/Google push), replaces the missing `.btn-secondary` class with `.btn-ghost`, and aligns status pill and action button cleanly inline.
- **Polish 15-Minute Price Chart Labels:** Adds a subtle background halo to `Now`, `Min`, and `Max` labels on the 15-minute price line chart so labels never collide with the curve.

## 0.18.0

- **4-Lever PV Module Optimization Engine (`GET /api/web/pv-modules`):** Combines Kilowert's self-calibrated 2-plane roof physics, 3D LiDAR / empirical horizon shading, blended tariff/feed-in value, and per-module optimizer readings to compute concrete quantified recommendations with estimated `kWh/yr` and `EUR/yr` gains:
  - **a) Optimierer nutzen:** Quantifies roof shading losses and advises enabling/connecting SolarEdge optimizers or installing module optimizers on heavily shaded strings.
  - **b) Modul XYZ reinigen:** Names specific soiled/underperforming modules below their roof-side peer median during unshaded sun (distinguished from LiDAR shade and faults).
  - **c) Dachfläche um X Module erweitern:** Compares modeled annual `kWh/kWp` and shading across East vs. West roof planes plus inverter DC/AC headroom to recommend the highest-yielding expansion count.
  - **d) X Module abbauen und woanders aufbauen:** Detects strong East/West shading asymmetry or chronically shaded modules and estimates relocation gains (or confirms both planes are balanced).
- **Roof Comparison & Optimization Cards:** Displays East vs. West annual specific yield, shading loss, dominant shadow sector, and all 4 recommendation cards in both classic Cockpit and `Neue Ansicht` (`PV-Optimierung`).

## 0.17.0

- **Mobile Push Notifications for Appliance Cycles (`Zentrale`):** Automatically discovers Home Assistant `notify.mobile_app_*` devices (iPhone, iPad, etc.), lets you select target devices and send a test alert (`POST /api/web/hub/notify-prefs`, `POST /api/web/hub/notify-test`), and offers 1-click "Fertig-Meldung" creation (`POST /api/web/hub/appliance-notify`) for washing machine, dryer, and dishwasher smart plugs while recognizing existing Home Assistant rules without creating duplicates.
- **Push-Enabled Learned Routines:** Applying learned `appliance_cycle` proposals in `Kilowert lernt` automatically includes the active mobile push targets alongside the Home Assistant persistent notification.
- **Per-Module PV Shading & Soiling ("Verdreckung") Analysis (`GET/POST /api/web/pv-modules`):** Auto-discovers per-module SolarEdge optimizer sensors, compares every panel against same-roof peers (East/West median) alongside LiDAR shading to distinguish shade from persistent soiling or faults, and persists custom panel names and roof sides locally in `/data/pv-modules.json`.

## 0.16.0

- **New Isometric Glass Dashboard (`Neue Ansicht`):** Replaces the optional preview with the full sunlit glass dashboard (center 3D house hero with live animated flows & pins, 4 bottom live metric cards, right Tag/Woche/Monat/Jahr sidebar with Solarertrag, Hausverbrauch, and Autarkie gauge), while keeping the classic Pro view 100 % intact via the 1-click `Pro` / `Neue Ansicht` switch.
- **Per-Instance Private House Hero (`GET/POST/DELETE /api/web/house-hero`):** Supports custom WebP/PNG/JPEG house renders persisted locally in `/data/` (never bundled in public images), with a clean built-in isometric SVG solar house fallback.
- **Seamless `Kilowert | Haus` 1-Click Switch:** Automatically detects an installed sibling `Haus 3D` panel via Home Assistant Core API and adds a matching top-left app switcher for zero-friction navigation between optimization and control.
- **Bidirectional Solar & Battery Discharge (`Solarstrom -> Ausspeichern`):** Yellow solar bar shrinks cleanly down to 0 kW and switches smoothly to emerald battery discharge (`Ausspeichern`) and grid import, plus an interactive 24-hour Solar & Battery charge/discharge chart modal.
- **15-Minute Line Chart for Daily Prices:** Switches the daily price chart in both the `Preise` tab and the new Dashboard from hourly bars to a 15-minute line chart.
- **Visible Data-Point Dots Across All Charts:** Displays crisp info dots wherever data values exist across `Preise`, `7-Tage`, `Cockpit`, `Ladeplaner`, `Bilanz`, and the new Dashboard.
- **Editable Monthly Base Fees (`Grundpreise`):** Persist monthly dynamic electricity, fixed-tariff comparison, gas, and metering standing charges (`/api/web/ha-base-fees`) and include them pro-rata in monthly & 12-month Bilanz totals.

## 0.15.1

- Scan TCP ports 80/4000/8883 in parallel across 96 workers so all 254 addresses of a `/24` LAN complete well within the scan budget and catch newly installed high-IP Shelly smart plugs reliably.
- Fix offline Shelly entries displaying an unrelated Shelly's LAN IP.

## 0.15.0

- **Unpaired Shelly Plug LAN Auto-Discovery:** Local LAN scanner detects brand-new Gen1/Gen2/Gen3 Shelly smart plugs (e.g. a newly installed dishwasher plug) via HTTP `/rpc/Shelly.GetDeviceInfo` & `/shelly`, filters out already-connected HA Shellys by device ID/MAC, and offers 1-click pairing directly inside `Zentrale`.
- **Persistent LAN IP Cache:** Remembers discovered LAN device IPs in `/data/hub-state.json` (14-day retention) so sleeping network printers always keep their pre-filled URL ready for 1-click pairing.
- **FRITZ!Box Password-Only Login & iRobot Pairing Guidance:** Makes FRITZ!Box username optional (empty default instead of `admin`) for password-only routers, and shows the iRobot Home-button WiFi-symbol instruction immediately while discovery runs (no dock required).
- **In-App Device Renaming (`POST /api/web/hub/device-rename`):** Rename connected devices directly inside Kilowert via Home Assistant's local WebSocket `config_entries/update` API (Ingress write-guarded).

## 0.14.1

- **Chart Tab Navigation in New View (`Neue Ansicht`):** Replace the native chart `<select>` dropdown on `Heute` with a direct pill tab bar (`Strompreis`, `Akku`, `Last & PV`, `Wärmepumpe`, `Solvis`, `Verbraucher`, `Alle`, etc.) supporting 1-tap switching, keyboard arrow navigation, desktop/tablet wrapping, and smooth horizontal touch scrolling on phones.

## 0.14.0

- **Optional New View (`Neue Ansicht`, browser-local toggle):**
  - Adds an opt-in switch to try the streamlined new Kilowert view directly on live house data (end price, PV, battery, heat pump, and grouped navigation) while keeping the classic view as the default.
  - Stored purely per browser (`localStorage`), so switching back and forth never modifies Home Assistant layout settings or other devices.
  - Serves cache-busted `preview.css` and `preview.js` assets.

## 0.13.2

- Raise HA config-flow client timeout to 55 s and HTTP server `WriteTimeout` to 65 s so Home Assistant's ~33 s iRobot Roomba UDP broadcast discovery completes cleanly and jumps straight to the 2-second Home-button pairing step.
- Show an explicit ~30 s progress hint in the `Zentrale` pairing box while iRobot discovery runs.

## 0.13.1

- Raise HTTP server `WriteTimeout` from 10 s to 45 s so slower Home Assistant discovery flows (such as iRobot Roomba UDP broadcast discovery) complete cleanly without hitting an Ingress 502 timeout.
- Fast-check TCP port 8883 before granting Roomba's embedded TLS handshake 1.5 s in the local LAN scanner.

## 0.13.0

- **In-Kilowert Guided Pairing (Home Assistant runs in the background):**
  - Pair local devices directly inside the `Zentrale` tab via Home Assistant Config Entry Flows (`POST /api/web/hub/pair/{start,step,abort}`, protected by the Ingress write guard) without switching into Home Assistant Settings.
  - **iRobot Roomba / Braava 1-Click Flow:** Automatically selects the LAN-discovered Roomba and jumps straight to the 2-second Home-button pairing step.
  - **Samsung SyncThru Printers (e.g. CLX-3180), Reolink LAN Cameras & FRITZ!Box:** Surfaces paused/ignored entries (`source == "ignore"`) cleanly, safely removes the ignore marker on connect, and pre-fills discovered IPs/URLs.
- **Bounded Local LAN Device Scanner:**
  - Automatically derives local private RFC1918 subnets (excluding Docker/Supervisor bridges) and identifies Samsung SyncThru printers (HTTP), OSRAM Lightify local gateways (TCP port 4000, including Philips Hue Bridge migration guidance), iRobot Roomba/Braava (MQTTS TLS cert), and Reolink LAN cameras.
- **UI Polish:** Compact inline action buttons on the Restlast-Analyse custom label rows and Hub device cards.

## 0.12.0

- **Kilowert lernt · Local Residual-Load Analysis (NILM, zero cloud AI):**
  - Auto-discovers the whole-house household load sensor and all individual live sub-meter power sensors (e.g. Shelly / EcoFlow smart plugs) while strictly excluding solar forecasts, thermal gas/heating sensors, inverter/grid/battery totals, and virtual HEMS category aggregates.
  - Computes a 7-day phase-skew-protected (`+/- 60 s`) residual power stream on a uniform 30-second grid to eliminate asynchronous timestamp ghost spikes and provide exact 100 % coverage accounting (direct sub-metered kWh, residual baseload W/kWh, and unexplained dynamic events kWh).
  - Classifies recurring unmetered power signatures deterministically into honest physical clusters (high-power stove/oven, thermostat-cycling oven/hob, 2-stage dishwasher heating blocks, short hairdryer/toaster/microwave bursts, and medium unknown loads) with confidence levels, recent example timestamps, and smart-plug hints.
  - Adds human-in-the-loop labeling, custom renaming, and dismiss/restore controls directly inside the `Zentrale` tab via `POST /api/web/hub/residual-label` (persisted in `/data/hub-state.json` and protected by the Ingress write guard).

## 0.11.3

- **Shadow-Mode Challenge Report & Benchmark Fairness:**
  - Separate End-SoC equalization (`End-SoC-Ausgleich`) out of the last calendar day row into its own footer row in the Challenge Report table alongside per-day `End-SoC (Ist / KW)` columns and a `Gesamt (bereinigt)` row, so daily cashflow and overnight carry-over are immediately transparent.
  - Value terminal stored battery energy symmetrically for both systems (`mean_price * disEff - 0.5 * wear`) instead of over-penalizing one side with full grid replacement costs.
  - Bridge short 1-2 slot (`<= 30 min`) add-on update/restart gaps continuously without resetting simulated SoC or triggering artificial mid-week segment penalties (while keeping exact `OfflineGapSlots` telemetry).
  - Use the real resolved battery capacity (`resolveBatteryCapKWh`) in `/api/web/shadow-benchmark` instead of the hardcoded 10 kWh default.

## 0.11.2

- **Plain-Language Battery Plan Explanations (Cockpit & Ladeplaner):** Display a concise live explanation directly below the Cockpit battery chart and Ladeplaner chart detailing why Kilowert currently chooses discharge, hold (grid supply), AC grid charging, PV charging, or standby, including target peak times, price spreads, break-even thresholds, and confirmation that decisions are based purely on future prices (not past purchase prices), plus richer per-slot hover tooltips.
- **Hold Spread Hysteresis & Day-Ahead Priority:** Require a minimum hold spread hurdle (`1.5 ct/kWh` + `0.12 ct/h` standby buffer) so evening peaks are not locked for marginal next-day spreads while genuine peak-shifting holds remain intact. Damp speculative 7-day forecast prices beyond confirmed EPEX Day-Ahead slots and align the Cockpit optimizer with the rolling 32-hour Ladeplaner horizon so both views always agree.

## 0.11.1

- Serve embedded `hub.js` static route for the new `Zentrale` tab.

## 0.11.0

- **Kilowert Hauszentrale (`Zentrale` tab, shortcut `z`):** Central view combining deterministic appliance cycle learning, house maintenance alerts, and local-first device onboarding with a live action badge in the top navigation bar.
- **Kilowert lernt (Appliance Cycle Learner & 1-Click Routines):** Detects recurring washer, dryer, and dishwasher cycles from smart-plug power histories (active peak, duration, energy, idle threshold) and proposes ready-to-create Home Assistant finished notifications with YAML preview, 1-click creation + reload, and dismiss/apply persistence in `/data/hub-state.json`, alongside checks for unavailable or conflicting automations.
- **Central Maintenance & Alert Center:** Consolidates robot vacuum wear/bin/error notices (Roborock & iRobot), deduplicated low sensor batteries (excluding phones and home BESS), humidifier water levels, and printer toner/ink alerts with 24-hour acknowledge persistence.
- **Local-First Auto-Discovery & Guided Onboarding:** Queries Home Assistant config entries and active discovery flows over the local WebSocket API and surfaces Tier-1/2/3 setup guidance for Reolink, iRobot Roomba/Braava, Roborock, Arlo, Shelly, and hybrid heating.

## 0.10.1

- **SolvisMax Stratified Buffer Capacity vs. WP Ceiling:** Separate total tank thermal capacity up to the 90 °C solarthermie cutoff (auto-calibrated against Solvis's own `StoredKWh` and `S1/S4/S9/S3` vertical layers) from the lower heat-pump temperature ceiling (~61 °C, up from 55 °C). Display true overall buffer fill % (`~49 %`, `29 / 59 kWh`) alongside remaining WP preheat headroom (`+kWh` to 61 °C) and mark the WP ceiling cleanly on the progress bar without falsely flagging the tank as 100 % full.
- **Solvis Solarthermie Idle-Drift Filter:** Raise the active solar pump threshold on `S17` to `0.5 l/min` and cross-check collector temperature `S8` against `S6` return temperature so idle zero-drift noise (`~0.13 l/min` on cold winter mornings) is never counted as solar thermal yield.

## 0.10.0

- **Dual-Path Battery Roundtrip Efficiency (PV-DC vs. Grid-AC):** Learn separate DC-PV and AC-grid-charge efficiencies from historical Home Assistant battery cycles via throughput-weighted 2-source OLS regression (`BatteryEffVersion = 2`, backwards-compatible with v1 profiles), use exact dual-path conversion losses in the battery DP optimizer, and display the live AC grid arbitrage break-even spread in the Ladeplaner UI.
- **Solvis Thermal Buffer ("Second Battery") + Real Heat Balance + Dynamic Hybrid Bivalence:** Evaluate live Solvis thermal buffer fill level, headroom kWh, preheat recommendations, and dynamic outside-/flow-temperature `COP(T_out, T_flow)` in the Cockpit and Bilanz/Steuerung views. Compute real 7-day and 30-day heat mix (`WP + Gas + physical Solarthermie S17 * Delta-T(S5-S6)`) via non-blocking async background LTS fetching, bypassing the upstream `solvis_control` Modbus register bug.
- **§ 14a EnWG Modul 1 + Modul 3 in Potential-Rechner:** Auto-detect regional VNB tariff presets (Westnetz, Bayernwerk, Netze BW, E.DIS) from pin coordinates, model statutory `> 4.2 kW` eligibility and toggleable Modul 1 + Modul 3 time-variable grid fees in the 8,760-hour EPEX backtest, and show signed Modul 3 uplift and Winter-NT kWh metrics.
- **Competitor / Heartbeat Shadow-Mode Benchmark & Printable 14-Day Report:** Add a balance-closed causal replay benchmark (`GET /api/web/shadow-benchmark`), a Bilanz challenge card, and a print/PDF-ready standalone report (`GET /shadow-report`) comparing observed competitor/Heartbeat operation against Kilowert on the exact same real-world load, PV, and price profile.
- **100 % Local Inverter Mode ("Cloud-Ausstieg" / SolarEdge SunSpec + Storage Modbus TCP):** Add a pure-Go vendor-neutral inverter driver (`internal/inverter/`) with RFC1918 LAN guard, safe hardware watchdog (`0xE00B`) write sequence and rollback, strictly dormant/Read-Only defaults (`enabled: false`) so active external controllers (such as 1KOMMA5 Heartbeat) are never disturbed, and a Steuerung UI setup and read-only live probe panel.

## 0.9.4

- Add per-device Cockpit timeframe controls inside `Layout` (persisted locally per device in `localStorage` so iPhone, iPad, and desktop each keep their own ideal readability setting): choose `24 h`, `48 h`, `60 h`, or `72 h`, and switch between `Mit 12 h Historie` and `Ab jetzt` (future-only view, e.g. next 24 h on iPhone without past history).
- Extend server Cockpit forecast horizon to 72 h (`cockpitFutureSlots = 288`, 84 h total buffer) so every timeframe works full-length both with and without 12 h history, with adaptive Berlin time ticks (3 h / 6 h / 12 h), dynamic panel titles, instant client-side re-slicing across all aligned timeline charts, and Hero card still evaluating the full forecast horizon.

## 0.9.3

- Add automatic SHA-256 content-hash cache busting (`?v=<hash>`, `ETag`, `304`, and `immutable` caching on versioned assets; `no-store` on HTML and unversioned asset requests) across all embedded HTML, JS, CSS, and SVG assets.
- Emit `X-Kilowert-Build` on `/api/web/*` responses and automatically refresh already-open browser/iPad tabs once after an add-on update (loop-guarded via `sessionStorage` and paused while typing in form fields) so updates take effect without manual reload.

## 0.9.2

- Fix battery DP hold logic (`ActHold`) when AC grid charging is rightly unprofitable: pure discharge holding (covering household load from the grid during cheaper hours to preserve stored SoC for pricier peak slots) incurs zero extra conversion loss or battery wear, so it is no longer discarded by the 5-cent AC-charge gate or drowned out by per-slot penalties.
- Respect live Home Assistant discharge lock (`binary_sensor.*_battery_no_discharge = on`) directly inside the battery optimizer and current Cockpit Entladesperre lane, and log `str_hold` in local `/data/shadow-log.jsonl`.
- Highlight planned Hold windows (`Speicher halten (Netz deckt Last)`) in both the Ladeplaner chart/cards/legend and the Cockpit 72h Battery & Decisions panels (`Halten (Shadow)`).
- Fix Cockpit "Als Nächstes" Hero banner when the planned heat-pump run continues uninterrupted to the end of the forecast horizon: display `"Wärmepumpe läuft geplant durch (gesamte Vorschau bis ...)"` instead of a truncated clock-only end time, and include the date whenever a multi-day block ends on a later calendar day.

## 0.9.1

- Update Solvis Cockpit chart colors for crisp readability in both Light and Dark modes: `Vorlauf HK 1 (S12)` is now black (`#111827` in Light mode, `#f8fafc` in Dark mode), and `Gasbrenner (%)` uses consistent solid signal red (`#dc2626`) across bars (`0.72` opacity), right axis, and legend so bars match the legend 1:1.

## 0.9.0

- Rebrand `stroooomer` to **Kilowert** (*Mehr aus jeder Kilowattstunde.*) with the new 4-quarter-hour petrol/gold mark, Light-Mode-First design tokens (Warmweiß `#F7F6F2` / Weiß `#FFFFFF` / Petrol `#0F5C55`), and a 1-click Dark Mode toggle in the topbar.
- Add the new 5-second **Heute** Hero Card at the top of the Cockpit (plain-German live status, gross electricity price, battery charge level + plain-German efficiency readout, solar/house summary, and next scheduled action) plus an `Einfach | Profi` view toggle (automatically keeping `Profi` active in Home Assistant Ingress so existing customized 72h layouts stay unchanged).
- Simplify tab labels (`Heute`, `Geld`, `Ladeplaner`, `Steuerung`, `7-Tage`, `Preise`) and jargon across all views while keeping add-on `slug: stroooomer`, options/schema, `#hash` routes, and all Home Assistant entity IDs (`binary_sensor.stroooomer_wp_freigabe`, `sensor.stroooomer_wp_status`, etc.) 100 % unchanged for seamless zero-downtime upgrades.

## 0.8.4

- Add a synchronized 72-hour `Solvis Heizung, Puffer & Brenner` panel to the Cockpit (shown automatically whenever a Solvis controller is online in Home Assistant, placed directly below the WP Plan with pixel-aligned vertical time axes, reorderable/hideable via Layout): plots Warmwasserpuffer (S1), Heizungspuffer oben (S4), Heizungspuffer unten (S9), Vorlauf HK 1 (S12), gas burner modulation bars (0-100 % on right axis), HK 1 pump activity strip, and thermal buffer stored energy (kWh).
- Fix Solvis hot-water discovery (`°C` unit & range check so `warmwasser_volumenstrom_s18` in `l/min` or disconnected `250 °C` sensors never overwrite Warmwasserpuffer S1), and display stored kWh, burner modulation %, and HK 1 pump status in `Steuerung -> Solvis SC3`.

## 0.8.3

- Upgrade `below_limit` open-end block optimizer (`selectBelowLimit`) to a backward DP that enforces both no net-expensive trailing suffix and no net-expensive leading prefix before valid standalone starts: genuine short interior price outliers are still bridged cleanly, while cheap overnight credit can no longer subsidize a multi-hour expensive morning or evening peak.
- Clarify the Ladeplaner PV KPI label as `PV-Ertrag (nächste 12/24 h)` (`rollierend ab jetzt`) to clearly distinguish it from the Cockpit full-day `PV Heute` total.

## 0.8.2

- Align `buildBatteryPlan` WP market-window evaluation to full Berlin delivery days (starting from midnight rather than `nowSlot`) so Dimension-B battery-reach detection matches `binary_sensor.stroooomer_wp_freigabe` and Cockpit 100 % during mid-block evaluations.

## 0.8.1

- Persist hybrid bivalence calculator settings (gas price Hs, condensing boiler efficiency % Hs, and auto vs. manual heat-pump COP such as Ochsner Europa Mini IWP 3.16) atomically in add-on preferences (`POST /api/web/ha-bivalence`) and browser storage so values survive reloads and updates, with clear Hi-vs-Hs condensing-boiler guidance.
- Add Dimension-B heat-pump switching ("Akku-Reichweiten-Freigabe", opt-in toggle in `Steuerung`): runs a causal 15-minute battery + PV reach simulation until the next cheap market-price window, with configurable turn-on SoC buffer (default 5 %), optional PV-only winter AC-battery guard, `MinPauseMinutes` cooldown protection, live `WPMinSoC` reserve safety stop, live kWh readout in `Steuerung`, Cockpit WP plan integration, and `trigger_dimension` / `battery_reach_*` Home Assistant sensor attributes.

## 0.8.0

- Add EnWG 14a Modul-1 and Modul-3 HEMS support with German VNB presets (Westnetz, Bayernwerk, Netze BW, E.DIS, plus custom profiles), time-variable NT/ST/HT gross grid fees, hard >= 4.2 kW dimming-limit enforcement, and an EEG non-export safeguard (`block_grid_export`).
- Wire Modul-3 price deltas and dimming limits directly into Cockpit 72h gross prices, the 15-minute DP battery optimizer, Ladeplaner timeline (showing a mint NT / amber HT tariff ribbon), persistent HA add-on preferences (`POST /api/web/ha-enwg14a`), and automatic discovery of `sensor.*_enwg14a_module`.
- Add a 4-way EnWG 14a annual tariff simulator inside `Bilanz` comparing Dynamic (without 14a), Fixed + Modul 1, Dynamic + Modul 1 & 3, and Fixed + Modul 1 & 3 on real measured hourly NT/ST/HT grid-import shares and learned battery roundtrip efficiency.
- Add the weekly DE-LU `stroooomer`-Strombriefing (`/briefing`, `/api/web/briefing`) for Cloud deployments (kept hidden inside local Home Assistant Ingress so local installations stay clutter-free).

## 0.7.2

- Add second `Bilanz` chart view: `24 Monate (-12 / +12)` showing up to 12 individual past measured months plus 12 individual projected future months (anchored to the household's own prior-year months and calibrated German DE-LU seasonal curves for missing months), separated by a `HEUTE` divider.
- Add a 3-scenario 12-month tariff decision summary (`12 Monate Dynamisch` vs. `12 Monate Fixtarif` vs. `Saison-Wechsel Winter Fix / Sommer Dynamisch`) directly above the 24-month chart.

## 0.7.1

- Add silent local 15-minute ex-ante shadow logging inside `/data/shadow-log.jsonl` (never leaves the local Home Assistant host, auto-pruned at 210 days, deduplicated per 15-minute slot across restarts), recording live Heartbeat battery signals, real power/SoC/price telemetry, and stroooomer's live battery/PV/load plan for an objective fair comparison over winter.
- Add Ingress-only `GET /api/web/shadow-log-summary` inspection endpoint.

## 0.7.0

- Redesign top navigation into 6 clear tabs: `Cockpit`, `Bilanz`, `Ladeplaner`, `Steuerung`, `7-Tage-Prognose`, and `Marktpreise` (preserving saved `last_view` preferences and `#hash` URLs).
- Add the new `Bilanz` tab (`GET /api/web/bilanz`) backed by Home Assistant 12-month Long-Term Statistics: real monthly dynamic-vs-fixed tariff comparison with configurable Fixtarif benchmark, 45-day AC grid-charge / Heartbeat audit using learned real-world battery roundtrip efficiency, and self-learned outside-temperature heat-pump heating curve `WP(T_außen)`.
- Add `Beste Startzeit` mode inside `Ladeplaner` with 1-click household appliance presets (Waschmaschine, Trockner, Spülmaschine, Sauna, Klimaanlage Boost) ranked against local PV shading forecast, battery SoC, and dynamic gross prices, plus a 24-hour negative-price and PV-surplus alert banner.
- Enhance `Steuerung` (`WP / Home Assistant`) with a live Hybrid bivalence calculator (gas vs. heat pump using live outside temperature + real grid costs/VAT with 1-click "Als WP-Limit übernehmen"), automatic Solvis SC3 status discovery (ready for January Modbus Port 502 activation while isolating Vorlauf/Puffer sensors from cellar room-temperature discovery), and Stage-2 readiness tracking for Schaltgruppe 2 and direct SolarEdge Modbus control.

## 0.6.7

- Add configurable `Mindestpause zwischen zwei Fenstern` (`min_pause_minutes`, 0-24 h in 0.25-h steps, quick chips `Aus (0 h)` / `2 h` / `4 h` / `5 h` / `6 h` / `8 h`) in the `WP / Home Assistant` tab, enforcing a minimum OFF interruption between any two heat-pump windows in both `below_limit` (open-end minimum-runtime blocks) and `daily_hours` modes.
- Add symmetric `inactiveSince` cooldown hold protection in `haBridge` and `EvaluateSignal`, eliminating inefficient short midday restarts (such as 1-hour midday dips) while preserving existing saved UI rules cleanly across upgrades.

## 0.6.6

- Add two-tier configurable battery reserve floors in the 15-minute DP optimizer and under "Tarif & Akku": `Haus Min-SoC (%)` (default `0 %`, allowing normal household load to use the full battery) and `WP-Batterie-Reserve (%)` (default `10 %`, preventing planned heat-pump load from draining the house reserve band).
- Display a dashed `WP-Reserve` reference line in both the Cockpit battery projection and Ladeplaner timeline, persist overrides in Home Assistant add-on preferences, and publish `min_soc_pct` and `wp_min_soc_pct` attributes on the native HA battery sensors.

## 0.6.5

- Upgrade the self-learning 7x24 weekday load profile (v3) to a tight rolling seasonal Gaussian window (~+-45 days around the current calendar date), ensuring opposite-season habits (such as summer midday oven use on Sun/Mon) do not dilute winter profiles and automatically return in summer.
- Add a conservative 50 % of nominal heat-pump power to predicted household load inside planned WP release windows (automatically muted during summer when 14-day WP telemetry confirms heating is off).
- Make all six 72-hour Cockpit timeline charts full-width with identical SVG dimensions and margins (`W=960, ml=98, mr=46`) so midnight, now, Day-Ahead, and crosshair lines align vertically pixel-for-pixel across every graph.

## 0.6.4

- Self-learning real-world battery roundtrip efficiency (RTE) from Home Assistant Long-Term Statistics: automatically detects cumulative battery charge/discharge energy counters (with automatic power-integration fallback) and fits a seasonal (~30-day SoC-matched) + 12-month empirical-Bayes RTE.
- Feed the learned efficiency directly into the Go DP battery optimizer, Cockpit 60 h shadow projection, Ladeplaner badges/details, and pushed Home Assistant sensor attributes (`roundtrip_eff_pct`, `roundtrip_eff_learned`, `roundtrip_eff_detail`), automatically tightening winter grid-arbitrage thresholds instead of relying on a fixed 88 % assumption.

## 0.6.3

- Remember the last opened view (e.g. Cockpit) across reloads and devices via `localStorage` and persistent Home Assistant add-on preferences (`/api/web/ha-layout`).
- Add customizable Cockpit card layout: long-press (~480 ms) on any chart card or tap the new `Layout` button to reorder cards (via touch/mouse drag handle or 1-tap up/down arrows), hide unused panels (such as 3D Shadow Map / Sky-Dome) into a compact bottom restore tray, or reset to the default layout.

## 0.6.2

- Improve smartphone and Home Assistant Companion App responsiveness: switch the mobile tab bar to a sleek single-row scrollable strip (reclaiming ~80 px at the top), replace remaining `1fr` stacked grids with `minmax(0, 1fr)` plus `min-width: 0` on cards/panels, make Ladeplaner mode toggles and KPI subtitles wrap cleanly without truncation, set form inputs to `16px` to prevent iOS auto-zoom, and add `touch-action: manipulation` on the 3D shadow map canvas.

## 0.6.1

- Fix weekday baseload separation when heat-pump power sensors only cover part of the household's history (preventing WP double-counting across wide `below_limit` windows so 24 h demand forecasts accurately match learned weekday kWh).
- Keep `sensor.stroooomer_akku_ziel_soc` at the current SoC (instead of `0 %`) when no grid-charge window is scheduled.

## 0.6.0

- Add self-learning 7x24 weekday household load profiling from Home Assistant Long-Term Statistics (seasonally weighted toward recent weeks, cleanly separating historical heat-pump load to avoid double-counting with planned WP blocks).
- Upgrade Ladeplaner and Cockpit battery projection to an exact 15-minute backward Dynamic Programming (DP) rolling 12 h / 24 h optimizer that automatically schedules 0, 1, or 2+ daily AC grid-charge windows while accounting for local PV forecasts, roundtrip efficiency, feed-in tariff, and battery wear.
- Add an Out-of-Band Boost control ("fill battery to X% within the next Y hours", e.g. for Sauna or high-demand events) with quick presets, live feasibility checks, and synchronized Cockpit SoC projection.
- Publish native Shadow-Mode Home Assistant battery advisor entities (`binary_sensor.stroooomer_akku_laden` and `sensor.stroooomer_akku_ziel_soc`), safely conflict-free alongside external battery controllers such as 1KOMMA5 Heartbeat.

## 0.5.1

- Upgrade the interactive 3D Shadow Map with real 10 cm true-color aerial orthophotos (OpenGeodata NRW WMS NW DOP, pixel-aligned to the 1 m DOM1/DGM1 LiDAR tile, cached locally without storing coordinates).
- Composite smooth anti-aliased 3D-LiDAR shadows directly over the real aerial photo in 2D top-down view and photo-texture extruded roofs and trees in 3D isometric view (with a Luftbild/Höhenmodell toggle and improved roughness-aware roof vs. tree classification).
- Add a default Nah (75 m) close-up zoom alongside Umfeld (150 m), an interactive Dach-Pin button to fine-tune the roof position on the map with live 1 m horizon recomputation, and a helpful warning banner if the Home Assistant Home zone sits off-roof.
- Immediately reload changed Home Assistant Home-zone coordinates on calibration (and lower the location cache TTL to 2 minutes), and prevent peak label collisions in the Sky-Dome around solstices.

## 0.5.0

- Self-calibrating local PV & shading forecast (Zero-Config): automatically reads up to 1 year of hourly PV Long-Term Statistics from Home Assistant, fits East/West roof geometry plus a 2D empirical shading mask S(azimuth, elevation), and generates 15-minute DWD ICON-D2 solar forecasts for both the Cockpit and the Battery Shadow Simulator (with 1-click Lokal/Solcast toggle and automatic out-of-sample accuracy benchmark).
- Interactive 360-degree Sun Path & Learned Shading Sky-Dome inside the Cockpit (worldwide, synchronized with live sun marker and direct click/drag time scrubbing).
- Interactive 1m-LiDAR 3D Shadow Map (150x150 m around the house, auto-cached locally from OpenGeodata NRW DOM1/DGM1 where available) with 2D top-down + 3D isometric views, season presets (Today / Jun 21 / Sep 22 / Nov 10 / Dec 21), time slider, and real-time day animation at 60fps.

## 0.4.2

- Fix below_limit block optimizer bug where a continuous overnight cheap window could be split by a 15-minute OFF gap around midnight to pull expensive evening/morning boundary slots into exact min-length blocks. All below_limit blocks now strictly start and end on slots below the configured limit while still bridging interior spikes.
- Show an inline timestamp and value pill directly on the clicked/tapped crosshair inside all 6 Cockpit timeline charts (including full planned block window on the WP Plan chart) and in the 7-day forecast chart.
- Keep the Cockpit synchronized cursor bar sticky while scrolling on tablets/iPads and preserve the tapped timestamp across 60s background refreshes.

## 0.4.1

- Fix right-edge overflow of watt values in the Cockpit "Live-Leistung" panel across desktop and tablet widths (balanced 50/50 split, flexible LED bar grid, and card overflow clipping).
- Show concise "WP links" / "WP rechts" labels in Live-Leistung (with full sensor name on hover) and widen the desktop Cockpit shell slightly for crisper charts.

## 0.4.0

- **Neuer Tab „Cockpit“ (72-h-EMS-Visualisierung im Dark-Grafana/EOS-Stil):** 7 synchronisierte SVG-Panels (-12 h Ist bis +60 h Prognose) mit gemeinsamem Crosshair, oranger Jetzt-Linie und violetter Day-Ahead-Grenze:
  1. **Entscheidungen & Waermepumpen** (Gantt-Swimlanes fuer WP Ist, WP Plan, Akku-Entladen, HA-AI-Entscheidungen und Go-Shadow-AC).
  2. **Verbraucher · Letzte 5 Tage** (gestapeltes kWh-Balkendiagramm mit Mitternachts-Split & 5-Tage-Mittel) + **Live-Leistung** (12-Segment-LED-Watt-Meter).
  3. **Strompreis · 72 h** (Brutto-Endpreis oder Boerse netto, Farbflaeche aus Day-Ahead + 7-Tage-Prognose, Einspeiseverguetung & WP-Limit).
  4. **Last & PV-Prognose · 72 h** (echte Hauslast/PV-History + mehrtaegige Solcast-PV-Prognose + geplante WP-Last).
  5. **Batterie SoC & Leistung · 72 h** (echter SoC/Leistung + rein lesende Go-Shadow-SoC-Prognose inkl. PV-Ueberschuss & Verschleissfilter).
  6. **Temperatur · 72 h** (lokale HA-Temperatursensoren + 72-h-Open-Meteo-Prognose, HA-Standort nur per Opt-in).
  7. **Waermepumpen: Ist & Plan · 72 h** (echte 15-Min-WP-Leistungsbalken vs. geplante `stroooomer`-Bloecke).
- **Brutto-Endpreis-Umrechnung & Auto-Discovery:** Erkennt lokale Home-Assistant-Sensoren (dynamische Preissensoren mit `grid_costs`/`vat_rate`, Batteriespeicher, PV, Solcast `detailedForecast`, Shelly-Verbraucher, Temperaturen) automatisch ueber Supervisor Ingress - komplett ohne zusaetzliche Konfiguration.

## 0.3.1

- **Frei editierbares Mindest-Zeitfenster (0 bis 24 Stunden):** Im Tab **WP / Home Assistant** und im **Ladeplaner** laesst sich das Mindest-Zeitfenster jetzt frei in 0,25-h-Schritten eingeben (inkl. Schnell-Chips wie `2 h`, `4 h`, `6 h`, `7 h`, `8 h`), statt auf 4 Stunden begrenzt zu sein. Auch das Add-on-Konfigurationsschema akzeptiert beliebige Minutenzahlen (`0` bis `1440`).
- **Klarere Schaltmodus-Wahl:** Zwei direkte Modus-Buttons (**Guenstige Fenster (< Limit)** ohne feste Betriebsdauer vs. **Feste Laufzeit / Tag**) machen sofort sichtbar, wann das Feld „Laufzeit pro Tag“ gar nicht noetig ist.
- **Saubere Automations-Anzeige in Home Assistant:** Das generierte Automation-YAML prueft jetzt ueber Top-Level-`conditions:`, ob wirklich ein Shelly geschaltet werden muss - der periodische 5-Minuten-Heartbeat-Check markiert die Automation dadurch nicht mehr faelschlich als „Ausgefuehrt“.

## 0.3.0

- **Home Assistant Switch-Picklist direkt im UI:** Im Tab **WP / Home Assistant** listet `stroooomer` alle vorhandenen `switch.*`-Schalter aus Home Assistant mit Friendly Name, aktuellem Live-Status (`EIN` / `AUS` / `Offline`) und Suchfilter auf (ausgewaehlte und Shelly-/Waermepumpen-Schalter stehen ganz oben). Kein Abtippen von Entity-IDs mehr noetig.
- **Letzte Werte serverseitig merken & live aktivieren:** Aenderungen an Schaltmodus, Stunden, Mindest-Zeitfenster, Preislimit, ausgewaehlten Schaltern und Offline-Fallback lassen sich direkt im UI per **Fuer Home Assistant aktivieren & speichern** dauerhaft in `/data/ha-ui-prefs.json` speichern und werden sofort ohne Add-on-Neustart an Home Assistant gepusht (automatisch synchron auf Tablet, Smartphone und Desktop).
- **Ladeplaner-Einstellungen merken:** Energiemenge, Ladeleistung, Mindest-Zeitfenster, Frist-Preset, Preislimit und Strategie im Ladeplaner werden im Add-on ebenfalls persistent gespeichert.
- **Sicherheit:** Die Picklist- und Speicher-Endpunkte akzeptieren ausschliesslich Home Assistant Supervisor Ingress (`172.30.32.2` + `X-Ingress-Path`) sowie gepruefte Write-Header.

## 0.2.0

- **Keine `configuration.yaml` mehr noetig:** Neues `homeassistant_api: true` pusht `binary_sensor.stroooomer_wp_freigabe`, `sensor.stroooomer_wp_status` und `sensor.stroooomer_boersenpreis` (ct/kWh) alle 30 Sekunden automatisch direkt in Home Assistant.
- Grafische Add-on-Konfiguration (100 % Tablet-/iPad-tauglich) fuer Schaltmodus (`daily_hours` / `below_limit`), Stunden pro Tag, Mindest-Zeitfenster (`0`/`30`/`60`/`120`/`180`/`240` Min), Preislimit und mehrere Shelly-Schalter (`switch.*`).
- Taktschutz je einzelnem Shelly-Schalter (resistent gegen WLAN-Reconnects), Fail-Safe `unavailable` bei fehlenden/abgelaufenen Preisen oder Add-on-Stopp sowie kompakter Heartbeat ohne Recorder-Aufblaehung.
- Web-UI erweitert um Multi-Shelly-Eingabe, waehlbaren Offline-Fallback (`AUS` / `EIN`) und Heartbeat-Ueberwachung.

## 0.1.0

- Initiales Home Assistant Add-on Release fuer `aarch64`, `armv7` und `amd64`.
- Lokaler DE-LU EPEX Day-Ahead-Preisserver (15-Min-Takt) mit 7-Tage-Prognose, Ladeplaner und WP/Home-Assistant-Signal-API (`GET /api/web/signal`).
- Persistenter Offline-Cache unter `/data/prices-cache.json` (bis zu 48 h Puffer) und Home Assistant Ingress inkl. Nabu Casa.
