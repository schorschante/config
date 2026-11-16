# HLK-LD2450 ESP32 PC Suspend System

## Projekt-Übersicht

Automatisches PC-Suspend-System basierend auf mmWave-Radarsensor. Der ESP32 überwacht mit dem HLK-LD2450 Sensor die Anwesenheit am Schreibtisch und suspendiert den PC automatisch wenn niemand näher als 2m ist.

## Hardware

### Komponenten
- **ESP32 Dev Board** (esp32dev)
- **HLK-LD2450** mmWave Radar Sensor (24GHz)
  - 1T2R (One-Transmitter-Two-Receiver)
  - Tracking bis zu 3 Personen gleichzeitig
  - Max. Reichweite: 6 Meter
  - Kommunikation: UART (256000 Baud) + Bluetooth

### Verkabelung

```
HLK-LD2450          ESP32
├─ 5V        →      5V (oder VIN)
├─ GND       →      GND
├─ TX        →      GPIO16 (RX)
└─ RX        →      GPIO17 (TX)
```

**Stecker:** ZH1.5mm 4-Pin Connector

### Sensor-Montage

- **Position:** Vertikal an der Wand montiert (hochkant)
- **Höhe:** 1,5-2m über dem Boden
- **Ausrichtung:** 
  - USB-C Buchse unten
  - Pins/Lötpads oben
  - Schaut horizontal in den Raum
- **Orientierung:** 
  - Y-Achse zeigt nach vorne (in den Raum)
  - X-Achse ist vertikal (hoch/runter durch 90° Drehung)

## Software

### ESPHome Configuration

**Datei:** `hlk-ld2450-esp32.yaml`

#### Wichtige Parameter

- **UART:** GPIO16 (RX), GPIO17 (TX), 256000 Baud, RX Buffer 2048
- **Distanz-Schwelle:** konfigurierbar per Web-UI ("Schreibtisch Entfernung", 500–6000mm), Standard: 2000mm (2 Meter)
- **Suspend Timeout:** konfigurierbar per Web-UI ("PC Suspend Timeout", 0–60 min, 0 = deaktiviert), Standard: 5 min
- **Safety Delay:** entfernt (blockierte Main-Loop via `delay: 3s` im interval-Block)
- **Throttle:** 500ms (Sensor-Update-Rate)
- **WiFi Reboot Timeout:** 3 Minuten (reduziert von 15min — kuerze Wartezeit bei WiFi-Drop)
- **WiFi Output Power:** 10 dB (reduziert von Default ~20 dBm — hilft dem ESP32 sich auf den nahegelegenen Devolo-Knoten zu fokussieren)
- **Status-Log:** alle 30s — zeigt Countdown wenn niemand erkannt aber `desk_occupied` noch ON

#### Datenformat

Der LD2450 sendet Werte in **Millimetern**.

**UART Frame Format:**
```
AA FF 03 00 = Header
XX XX       = Target 1 X (mm, Little Endian)
YY YY       = Target 1 Y (mm, Little Endian)
SS SS       = Target 1 Speed (mm/s)
...         = Target 2, Target 3
55 CC       = Footer
```

#### Filter-Logik

Die ld2450-Distanz-Sensoren sind intern (`_raw`). Template-Sensoren wrappen sie mit `target_count`-Gating:

```yaml
# Intern (kein HA-Export)
target_1:
  distance:
    id: dist1_raw
    internal: true
    filters:
      - throttle: 500ms

# Template-Sensor mit target_count-Gate + NaN-Schutz
- platform: template
  name: "Person 2 Entfernung"
  id: dist2
  lambda: |-
    float tc = id(target_count).state;
    if (isnan(tc) || tc < 2) return 0.0f;
    float d = id(dist2_raw).state;
    if (isnan(d) || d <= 0 || d > 6000) return 0.0f;
    return d;
  update_interval: 500ms
```

**Warum template statt direkte ld2450-Sensoren?**

Der ld2450-ESPHome-Komponente sendet **keine Updates** für inaktive Target-Slots. Wenn Person 2 weg ist, bleibt `dist2_raw` am letzten Wert stehen (z.B. 1760mm) bis eine neue Person in Slot 2 erkannt wird. Das `target_count`-Gate setzt `dist2` auf 0 sobald der Radar nur noch 1 Person meldet, unabhängig vom veralteten `dist2_raw`-Wert.

**Wichtig: NaN-Check ist zwingend!**

Sensor-`state` ist initial `NAN` (kein Wert empfangen). IEEE754-Vergleiche mit NaN sind immer `false`:
- `NAN < 1` = `false` → kein early return, NaN wird weitergegeben
- `NAN <= 0` = `false`, `NAN > 6000` = `false` → Bereich-Check greift nicht

Ohne `isnan()`-Guard liefern die Template-Sensoren beim Startup NaN statt 0.0f, was zu falschen Auswertungen in `desk_occupied` und der Interval-Logik führen kann.

### PC Suspend Service

**Standort:** `~/services/suspend-server.py`

#### Python Service

```python
#!/usr/bin/env python3
from flask import Flask
import subprocess

app = Flask(__name__)

@app.route('/suspend', methods=['GET', 'POST'])
def suspend():
    print("💤 PC wird suspendiert...")
    subprocess.run(['systemctl', 'suspend'])
    return 'Suspending system...', 200

@app.route('/status')
def status():
    return 'Server running', 200

if __name__ == '__main__':
    print("🚀 PC Suspend Server läuft auf Port 5000")
    app.run(host='0.0.0.0', port=5000)
```

#### Systemd Service

**Datei:** `/etc/systemd/system/pc-suspend.service`

```ini
[Unit]
Description=PC Suspend Server
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/schorsch/services/suspend-server.py
Restart=always
User=root

[Install]
WantedBy=multi-user.target
```

#### Installation (Arch Linux)

```bash
# Flask installieren
sudo pacman -S python-flask

# Service aktivieren
sudo systemctl enable pc-suspend
sudo systemctl start pc-suspend

# Status prüfen
sudo systemctl status pc-suspend
curl http://localhost:5000/status
```

## Funktionsweise

### Logik-Flow

1. **Sensor trackt Personen** im Raum (bis zu 3 gleichzeitig)
2. **Distanz-Check:** Ist jemand näher als 2000mm (2m)?
3. **Wenn JA:**
   - Binary Sensor `desk_occupied` = ON
   - PC bleibt an
   - Log: "✅ Jemand am Schreibtisch - PC bleibt an"

4. **Wenn NEIN:**
   - `no_presence_since_ms` wird gesetzt (Startzeit der Abwesenheit)
   - Status-Log alle 30s: "AN - aber seit Xs niemand erkannt! PC suspend in Ys"
   - Nach konfiguriertem Timeout (Web-UI): `suspend_sent` = true
   - Sende HTTP POST zu `http://<PC-IP>:5000/suspend` (kein zusätzlicher Delay mehr)
   - PC suspendiert
   - Log: "⚠️ NIEMAND am Schreibtisch - PC wird suspendiert..."

### Szenarien

| Szenario | Person 1 | Person 2 | PC Status |
|----------|----------|----------|-----------|
| Du am Schreibtisch | 1500mm | - | AN ✅ |
| Frau hinten | 3500mm | - | SUSPEND nach 5min ⚠️ |
| Beide, du vorne | 1500mm | 3500mm | AN ✅ |
| Beide hinten | 3500mm | 4000mm | SUSPEND nach 5min ⚠️ |
| Raum leer | - | - | SUSPEND nach 5min ⚠️ |

## Konfiguration

### HLKRadarTool App (Bluetooth)

**Kritisch für zuverlässige Erkennung!**

1. **App installieren:**
   - Android: "HLKRadarTool" (Play Store)
   - iOS: "HLKRadarTool" (App Store)

2. **Mit Sensor verbinden** (Bluetooth)

3. **Einstellungen anpassen:**
   - **Sensitivity:** High oder Max (wichtig für Still-Target-Detection!)
   - **Max Detection Range:** 6 Meter
   - **Min Detection Range:** 0,5 Meter
   - **Detection Zones:** Bereich um den Schreibtisch einzeichnen
   - **Ignore Zones:** Bereiche außerhalb des Raums ausblenden
   - **Multi-Target Mode:** ON (für 2 Personen)

4. **Firmware-Update:** Falls verfügbar durchführen

### ESPHome Anpassungen

#### Distanz-Schwelle ändern

**Über Web-UI konfigurierbar** (kein Reflash nötig):
- Web-UI öffnen: `http://ESP32_IP`
- "Schreibtisch Entfernung" auf gewünschten Wert setzen (500–6000mm, Schritt: 100mm)
- Wert wird auf dem Gerät gespeichert (überlebt Neustart)

#### Verzögerung ändern

**Über Web-UI konfigurierbar** (kein Reflash nötig):
- Web-UI öffnen: `http://ESP32_IP`
- "PC Suspend Timeout" auf gewünschten Wert setzen (0–60 min)
- **0 = Suspend deaktiviert** (PC geht nie aus)
- Wert wird auf dem Gerät gespeichert (überlebt Neustart)

#### PC-IP ändern

**Über Web-UI konfigurierbar** (kein Reflash nötig):
- Web-UI öffnen: `http://ESP32_IP`
- "PC IP-Adresse" auf die neue IP setzen
- Wert wird auf dem Gerät gespeichert (überlebt Neustart)

#### WiFi-Credentials ändern

**Über Web-UI konfigurierbar** (kein Reflash nötig):
- Web-UI öffnen: `http://ESP32_IP`
- "WiFi SSID" auf neue SSID setzen (entity_category: config, max 32 Zeichen)
- "WiFi Passwort" auf neues Passwort setzen (mode: password, max 64 Zeichen)
- Button "WiFi Einstellungen anwenden" klicken
- ESP32 speichert Credentials in NVS via `save_wifi_sta()` und startet in 2s neu
- Falls Verbindung fehlschlaegt: Fallback-AP "HLK-LD2450 Radar Fallback" (Passwort: esphome123) wird geoeffnet

## Debugging

### Crash-Diagnose

**"Letzter Crash"** in der Web-UI / HA zeigt Datum, Uhrzeit und Grund des letzten bug-bedingten Reboots (bleibt erhalten uber normale Neustarts hinweg). Schreibt nur bei: Panic/Crash, Interrupt WDT, Task Watchdog, Watchdog, Brownout.

**"Letzter Reset-Grund"** in der Web-UI zeigt den Grund des letzten Reboots (auch normale):

| Wert | Bedeutung |
|------|-----------|
| Power On | Normaler Start oder USB-Flash (esptool RTS-Reset) |
| Software Reset (OTA) | OTA-Update erfolgreich |
| Panic/Crash | Software-Fehler → Logs prüfen |
| Task Watchdog | Task hat zu lange geblockt |
| Interrupt Watchdog | Interrupt-Handler zu langsam |
| Brownout | Stromversorgung zu schwach |

**Wichtig:** Nach einem USB-Flash steht immer "Power On" (esptool macht Hardware-Reset). Der echte Crash-Grund ist nur sichtbar wenn der ESP32 **von selbst** neu bootet. Stecker ziehen also nur wenn der ESP gar nicht mehr reagiert — nicht zur Diagnose.

### ESP32 Logs

```bash
# Live Logs
esphome logs hlk-ld2450-esp32.yaml

# Nur wichtige Events
esphome logs hlk-ld2450-esp32.yaml | grep -E "(pc_control|status|Person)"

# Nur PC-Control
esphome logs hlk-ld2450-esp32.yaml | grep "pc_control"
```

### PC Service Logs

```bash
# Service Status
sudo systemctl status pc-suspend

# Live Logs
sudo journalctl -u pc-suspend -f

# Letzte 50 Zeilen
sudo journalctl -u pc-suspend -n 50 --no-pager
```

### Häufige Probleme

#### Sensor erkennt niemanden

**Symptom:** UART sendet nur `00:00:00:00...` obwohl Person im Raum

**Ursachen:**
1. **Empfindlichkeit zu niedrig** → HLKRadarTool: Sensitivity erhöhen
2. **Detection Zone falsch** → Zone nicht auf Schreibtisch fokussiert
3. **Montage ungünstig** → Sensor schaut am Schreibtisch vorbei
4. **Person zu still** → Bewege dich (Arme schwenken) zum Testen

**Lösung:** HLKRadarTool App nutzen und Live-View prüfen!

#### Extreme Distanz-Werte (>10m)

**Symptom:** `Person 1 Entfernung >> 6535 cm` (65 Meter!)

**Ursache:** Phantom-Targets durch Reflexionen (Wände, Fenster, Metall)

**Lösung:**
1. **Ignore Zones** in HLKRadarTool setzen
2. **Max Range** auf 6m begrenzen
3. **Filter prüfen:** `if (x < 0 || x > 600) return {};`

#### PC suspendiert nicht

**Check 1: Service läuft?**
```bash
sudo systemctl status pc-suspend
curl http://localhost:5000/status
```

**Check 2: Firewall blockiert?**
```bash
sudo firewall-cmd --add-port=5000/tcp --permanent
sudo firewall-cmd --reload
```

**Check 3: ESP32 erreicht PC?**
- Web-UI öffnen: `http://ESP32_IP`
- Button "Test PC Verbindung" klicken
- Logs prüfen

#### Sensor "hängt" scheinbar

**Symptom:** Lange Pausen ohne Sensor-Updates

**Realität:** Sensor hängt nicht! Er sendet nur keine Updates wenn:
- Keine Targets erkannt werden (alle Werte = 0)
- Werte sich nicht ändern
- `throttle` Filter aktiv ist

**UART sendet weiterhin kontinuierlich Daten!**

## Network Configuration

### IP-Adressen

- **PC:** `192.168.178.110` (konfigurierbar per Web-UI — "PC IP-Adresse")
- **ESP32:** `192.168.178.187` (DHCP, zuletzt gesehen 2026-05-18)
- **Service Port:** `5000` (HTTP)

### Firewall

Port 5000 muss erreichbar sein für ESP32. **ufw** ist aktiv — Regel einmalig setzen:

```bash
sudo ufw allow 5000/tcp
```

Ohne diese Regel schlägt der HTTP-Request vom ESP32 mit `ESP_ERR_HTTP_CONNECT` fehl, obwohl der Service läuft.

## Technische Details

### ESPHome Version

- **ESPHome:** 2026.10.2
- **Framework:** Arduino
- **Board:** esp32dev

### ESPHome Docker Setup

ESPHome läuft als Docker-Container (Name: `esphome`) auf dem Server `192.168.178.192:6052`.

- **Config-Mount:** `/home/schorsch/esphome/config` → `/config` (im Container)
- **Web-UI:** http://192.168.178.192:6052
- **Service:** `/etc/systemd/system/esphome.service`

**Kompilieren und OTA-Flash:**
```bash
docker exec esphome esphome run /config/hlk-ld2450-esp32.yaml --no-logs
```

**Logs streamen:**
```bash
docker exec esphome esphome logs /config/hlk-ld2450-esp32.yaml
```

**Build-Cache leeren (bei CMake-Konflikten):**
```bash
docker exec esphome rm -rf /config/.esphome/build/radar-sensor/.pioenvs
```

**Bekannter Fallstrick:** Nach Integrations-Wechseln kann der CMake-Cache einen Fehler "Multiple ways to build the same target" produzieren (z.B. `esp_efuse_fields.c`). Dann `.pioenvs` löschen und neu bauen.

### Sensor Spezifikationen

- **Typ:** HLK-LD2450
- **Frequenz:** 24 GHz (FMCW)
- **Targets:** Max. 3 gleichzeitig
- **Reichweite:** 0,5 - 6 Meter
- **Genauigkeit:** ±10cm
- **Update-Rate:** ~2,5 Hz (alle ~400ms)
- **Stromverbrauch:** ~300-500mA @ 5V

### Koordinatensystem

```
Sensor-Sicht (nach Rotation):

         ↑ +X (vertikal hoch)
         │
         │
    ─────┼───── Y → (horizontal in den Raum)
         │
         ↓ -X (vertikal runter)
```

**Wichtig:** Durch vertikale Montage ist X-Achse vertikal (nicht horizontal links/rechts)!

## Erweiterungsmöglichkeiten

### Wake-on-LAN (WOL)

PC automatisch aufwecken wenn Person <2m:

```yaml
# WOL hinzufügen
button:
  - platform: wake_on_lan
    name: "PC Aufwecken"
    target_mac_address: "XX:XX:XX:XX:XX:XX"
```

### MQTT Integration

Statt HTTP direkt MQTT nutzen:

```yaml
mqtt:
  broker: 192.168.178.1
  
binary_sensor:
  - platform: template
    id: desk_occupied
    on_state:
      then:
        - mqtt.publish:
            topic: "home/office/desk/occupied"
            payload: !lambda 'return x ? "ON" : "OFF";'
```

### Home Assistant Integration

Über ESPHome API automatisch in HA verfügbar:
- `binary_sensor.person_am_schreibtisch`
- `sensor.person_1_entfernung`
- `button.test_pc_verbindung`

### Zonen-basierte Erkennung

Unterschiedliche Bereiche definieren:

```yaml
binary_sensor:
  - platform: template
    name: "Schreibtisch Zone"
    lambda: |-
      # Nur vorderer Bereich
      return (id(y1).state > 50 && id(y1).state < 250 &&
              id(x1).state > -100 && id(x1).state < 100);
```

## Datenschutz & Sicherheit

### Bluetooth-Sicherheit

**WARNUNG:** Der LD2450 hat **keine** Bluetooth-Authentifizierung!

- Jeder in BT-Reichweite (~10m) kann sich verbinden
- Kann Sensor-Einstellungen ändern
- Kann Live-Tracking-Daten sehen

**Empfehlung:** Nach Konfiguration nicht mehr per BT verbinden.

### Daten-Privacy

- Sensor speichert **keine** Daten
- Nur Live-Koordinaten (X/Y in cm)
- Keine Kamera, keine Bilder
- Anonyme Positions-Daten

### Service-Sicherheit

- Service läuft als `root` (für `systemctl suspend`)
- Keine Authentifizierung (localhost only empfohlen)
- Für externe Zugriffe: Firewall-Regel setzen

## Wartung

### Firmware Updates

**ESP32:**
```bash
esphome run hlk-ld2450-esp32.yaml
```

**LD2450 Sensor:** Via HLKRadarTool App

### Service Neustart

```bash
sudo systemctl restart pc-suspend
```

### Logs rotieren

```bash
# Journald automatisch (systemd)
sudo journalctl --vacuum-time=7d
```

## Lizenz & Credits

- **ESPHome:** MIT License
- **HLK-LD2450:** Hi-Link Electronic (Shenzhen)
- **Flask:** BSD License

## Changelog

### v3.3 (2026-11-16)
- Neu: `wifi: output_power: 10dB` — reduzierte Sendeleistung zur Devolo-Mesh-Stabilitaet
- Idee: Mit niedrigerer Sendeleistung sieht der ESP32 nur den 1m entfernten Devolo-Knoten als klar staerksten AP und wird nicht zwischen drei gleichwertigen APs (B8:BE:F4:DC:65:BE, B8:BE:F4:DC:62:8A, E0:28:6D:DA:CF:CF) hin- und hergeschoben
- Diagnose vorher: Serial-Log zeigte dauerhaften Devolo-Loop: alle 3 APs rotierten mit 'Auth Expired' und 'Handshake Failed' — kein Software-Crash, reines AP-Steering-Problem
- USB-Flash auf 10:06:1c:81:38:4c erfolgreich (12:49, ESPHome 2026.10.2)
- Post-Flash 2-Minuten-Log: 0x Auth Expired, 0x Handshake Failed — Geraet verbunden und stabil
- RAM: 28.3% (51124/180736 bytes), Flash: 55.9% (1026675/1835008 bytes) — identisch zu v3.2
- **2h-Messung (14:08–16:08, Serial-Monitor /dev/ttyUSB0):**
  - Disconnects gesamt: **2** (beide bei Boot-Sequenz in ersten 6s: 1x Association Expired + 1x Connecting failed callback)
  - Nach dem initialen Boot: **0 Disconnects in 114 Minuten Dauerbetrieb**
  - Rate: **1.0/h = 0.02/min**
  - Crashes/Resets: 1 (POWERON_RESET = normaler Boot, kein Crash)
  - Vergleich VOR 10dB: 24.000+ Disconnects in 20h = 1.200/h = 20/min
  - **Verbesserung: Faktor ~1200x** — output_power: 10dB loest das Devolo-Roaming-Problem vollstaendig

### v3.2 (2026-11-10)
- Revert: web_server version: 3 → version: 2 (stabil, kein SSE-Bug-Risiko)
- Revert: Framework auf Arduino zurueck (war fuer version-3-Test nicht geaendert worden, aber explizit bestaetigt)
- OTA-Flash auf 192.168.178.187 erfolgreich (ESPHome 2026.10.2)
- RAM: 28.3% (51124/180736 bytes), Flash: 55.9% (1026667/1835008 bytes) — identisch zu v3.1
- Hinweis: firmware.factory.bin liegt unter `build/` (nicht `.pioenvs/`) — ESPHome 2026.x nutzt ESP-IDF Build-System auch fuer Arduino-Framework
- Geraet nach OTA: 5/5 Pings beantwortet, stabil online

### v3.1 (2026-11-05)
- web_server: version: 2 → version: 3 (Test ob SSE-Bug aus ESPHome 2026.1.0 behoben)
- OTA-Flash auf 192.168.178.187 erfolgreich (ESPHome 2026.10.2, ESP-IDF 5.5.6)
- RAM: 28.3% (51124/180736 bytes), Flash: 55.9% (1026667/1835008 bytes) — identisch zu v3.0
- Ping-Monitor 2 min (12x alle 10s): alle Pings beantwortet, kein spontaner Crash
- Fallstrick-Dokumentation aktualisiert: Bug historisch, Stand 2026.10.2 scheinbar behoben
- Hinweis: Browser-Test (SSE-Trigger) noch ausstehend

### v3.0 (2026-11-05)
- Neu: Text-Sensor "Letzter Crash" (id: last_crash, platform: template, entity_category: diagnostic, icon: mdi:bug-outline)
- Neu: `time: platform: homeassistant id: ha_time` hinzugefuegt (war vorher nicht vorhanden)
- Implementierung: `on_time_sync:` Lambda prueft `esp_reset_reason()` beim ersten Time-Sync nach Boot
- Schreibt NUR bei bug-bedingten Neustarts (ESP_RST_PANIC, ESP_RST_INT_WDT, ESP_RST_TASK_WDT, ESP_RST_WDT, ESP_RST_BROWNOUT)
- Format: "DD.MM.YYYY HH:MM – <Grund>" z.B. "05.11.2026 12:08 – Watchdog"
- Bei normalen Neustarts (OTA, Power-On, Software) bleibt der letzte Crash-Wert in HA erhalten (kein publish)
- Der bestehende "Letzter Reset-Grund"-Sensor (debug-Platform) bleibt unveraendert
- Timing: Time-Sync erfolgt nach WiFi-Verbindung mit HA — typ. 10-30s nach Boot
- RAM: 28.3% (51124/180736 bytes), Flash: 55.9% (1026667/1835008 bytes)
- OTA-Flash auf 192.168.178.187 erfolgreich (ESPHome 2026.10.2, ESP-IDF 5.5.6)

### v2.9.1 (2026-11-05) — USB-Flash wegen Boot-Panic
- Keine YAML-Aenderungen — reiner USB-Flash des bestehenden v2.9-Stands
- Anlass: Boot-Panic, OTA nicht erreichbar
- Port: /dev/ttyUSB0 (CH340, ESP32-D0WD-V3 rev3.1, MAC 10:06:1c:81:38:4c)
- ESPHome-Version beim Kompilieren: 2026.1.5 (venv, nicht Docker)
- Build: SUCCESS — RAM 12.2% (39888/327680 bytes), Flash 64.0% (1173791/1835008 bytes)
- Flash-Befehl: esptool direkt (venv), da Docker kein USB hat und idedata-Datei root-owned war
- Fallstrick dokumentiert: idedata-JSON root-owned → esphome run schlaegt nach erfolgreichem Build fehl → esptool direkt verwenden
- Firmware: firmware.factory.bin, 1239728 bytes, Hash verifiziert

### v2.9 (2026-11-05)
- Fix: Kritischer Heap-Leak durch 6 ungenutzte x/y-Sensor-Deklarationen in target_1/2/3 entfernt
- Entfernt: `x: id: x1`, `y: id: tgt_y1`, `x: id: x2`, `y: id: tgt_y2`, `x: id: x3`, `y: id: tgt_y3` (alle `internal: true`, nirgendwo referenziert)
- Ursache: Der ld2450-Treiber alloziert pro Frame (~2,5 Hz) Speicher fuer jeden deklarierten Sensor ohne ihn freizugeben → 57 KB Verlust in 44 Sekunden → Crash
- Fallstrick dokumentiert: Ungenutzte Sensor-Deklarationen im ld2450-Block verursachen Heap-Leak
- RAM: 28.2% (50956/180736 bytes), Flash: 55.8% (1023115/1835008 bytes)
- OTA-Flash auf 192.168.178.187 erfolgreich (ESPHome 2026.10.2, ESP-IDF 5.5.6)

### v2.8 (2026-11-05)
- Stabilitaetstest: `download_handlers.h` komplett aus der YAML entfernt (includes, on_boot Aufruf)
- `js_url: /ui.js` aus `web_server:` Block entfernt (war bereits als Fallstrick dokumentiert)
- Fix: `http_request: timeout: 500ms → 1s`, `watchdog_timeout: 3s → 2s` — PC-Nichterreichbarkeit blockiert den ESP jetzt maximal 1s statt potenziell laenger
- Download-Handler-Datei bleibt erhalten (`download_handlers.h`) — nur aus der YAML raus
- OTA-Flash auf 192.168.178.187 erfolgreich (3. Versuch, verschluesselt)
- RAM: 28.5% (51556/180736 bytes), Flash: 55.8% (1024519/1835008 bytes)

### v2.7 (2026-11-05)
- OTA-Flash auf 192.168.178.187 erfolgreich (ESPHome 2026.10.2, ESP-IDF 5.5.6)
- Keine YAML-Aenderungen — OTA nach Geraet wieder online
- Flash-Verlauf: 2 fehlgeschlagene Versuche (Connection reset, Timeout), Erfolg im 3. Versuch (verschluesselt via OTA encryption)
- RAM: 28.5% (51572/180736 bytes), Flash: 56.0% (1026923/1835008 bytes)

### v2.6 (2026-11-05)
- Fix: `delay: 3s` aus suspend-Block im `interval: 30s` entfernt — blockierte den gesamten ESP-Main-Loop
- Fix: `desk_occupied` Lambda via statischem millis()-Check auf 500ms Aufrufrate begrenzt — `update_interval` existiert nicht fuer binary_sensor.template, daher static-Variable-Trick in der Lambda
- Fix: `wifi: reboot_timeout` von 15min auf 3min reduziert — kuerze Wartezeit bei WiFi-Drop
- Fallstrick dokumentiert: `update_interval` ist fuer `sensor.template` gueltig, aber NICHT fuer `binary_sensor.template` — Workaround ist static millis() in der Lambda

### v2.5 (2026-08-11)
- OTA-Flash auf 192.168.178.187 erfolgreich (ESPHome 2026.7.3, ESP-IDF 5.5.5)
- Keine YAML-Aenderungen — reiner Reflash des bestehenden Stands
- Compiler-Warnings (format '%d' fuer uint32_t) sind bekannt und harmlos — kein Crash-Risiko

### v2.4 (2026-08-11)
- WiFi-Credentials ueber die ESPHome Web-UI konfigurierbar (kein Reflash noetig)
- Zwei neue `text`-Entities: "WiFi SSID" (id: wifi_ssid_input) und "WiFi Passwort" (id: wifi_pass_input)
  - `restore_value: true` — Werte bleiben nach Neustart erhalten
  - `entity_category: config` — in HA unter Konfiguration, nicht im Dashboard
  - WiFi Passwort: `mode: password` (in HA verdeckt dargestellt)
- Neuer Button "WiFi Einstellungen anwenden": ruft `save_wifi_sta()` auf dem `global_wifi_component` auf, dann `safe_reboot()` nach 2s
- `save_wifi_sta()` speichert Credentials in NVS und setzt neues STA — beim Neustart verbindet ESP32 damit
- `wifi_component.h` ist im generierten `esphome.h` bereits enthalten (kein zusaetzlicher Include noetig)
- OTA-Flash auf 192.168.178.187 erfolgreich

### v2.3 (2026-08-06)
- Fix: ESPHome Web-UI zeigte nach `js_url: /ui.js` nur den Download-Button, vollstaendige ESPHome-UI fehlte
- Ursache: `js_url` in `web_server:` ersetzt das ESPHome CDN-Script komplett. Die HTML-Seite enthaelt danach nur `<script src="/ui.js">`, das echte ESPHome-Frontend (CDN-JS das `<esp-app>` definiert) wird nie geladen. Nur das eigene Mini-JS laeuft, aber in einem leeren Body.
- Fix: `js_url: /ui.js` aus der YAML entfernt. ESPHome liefert wieder das Standard-CDN-Script.
- Neuer Endpoint `/downloads` liefert eine eigene HTML-Seite mit Download-Link und Zurueck-Link zur ESPHome-UI.
- `/dl` (Datei-Download) und `/downloads` (Download-Seite) bleiben als Handler in `download_handlers.h` erhalten.
- `UiJsHandler` und `UI_JS`-String aus `download_handlers.h` entfernt (nicht mehr benoetigt).
- OTA-Flash auf 192.168.178.187 erfolgreich

### v2.2 (2026-08-06)
- Fix: ESPHome Web-UI zeigte nach JS-Injection nur den Download-Button, der Rest der UI fehlte
- Ursache: `document.addEventListener('DOMContentLoaded', ...)` mit `document.body.prepend()` unterbrach die Lit/Polymer Web Components Initialisierung
- Fix: `window.addEventListener('load', ...)` statt `DOMContentLoaded` -- damit sind Web Components vollstaendig initialisiert
- Fix: `document.body.appendChild()` mit `position:fixed;bottom:16px;right:16px` statt `prepend()` -- verschiebt nichts im DOM
- Hinweis: Dieser Fix hat das Problem nicht behoben, da die eigentliche Ursache `js_url` war (behoben in v2.3)
- OTA-Flash auf 192.168.178.187 erfolgreich

### v2.1 (2026-08-06)
- Download-Button fuer suspend-server.py direkt in der ESPHome Web-UI
- `download_handlers.h`: Zwei HTTP-Handler (`/dl` liefert Script als Download, `/ui.js` liefert Button-JS)
- Script ist direkt in der .h eingebettet (kein www/-Verzeichnis noetig)
- `web_server: js_url: /ui.js` injiziert Button automatisch beim Laden der Seite
- Technischer Hinweis: `canHandle()` muss `const` sein (ESPHome 2026.7.3); `url_to(buf)` statt depreciertem `url()` verwenden; `global_web_server_base` ist der globale Pointer auf die WebServerBase-Instanz
- OTA-Flash auf 192.168.178.187 erfolgreich

### v2.0 (2026-08-04)
- Uptime-Anzeige auf lesbares Format umgestellt: `Xd Yh Zm` (z.B. "2d 3h 45m")
- Numerischer `uptime_sensor` ist jetzt `internal: true` (kein HA-Export mehr in Sekunden)
- Neuer `text_sensor` "Uptime" mit Template-Lambda ersetzt den alten numerischen Sensor
- OTA-Flash erforderlich

### v1.9 (2026-05-18)
- ESPHome Version Text-Sensor ergänzt (`platform: version`, entity_category: diagnostic)
- Sensor war bisher nicht vorhanden — zeigt laufende ESPHome-Version in Web-UI und HA
- OTA-Flash auf 192.168.178.187 erfolgreich

### v1.8 (2026-05-18)
- OTA-Flash auf ESPHome 2026.4.5
- ESP32-IP `192.168.178.187` dokumentiert (via `getent hosts radar-sensor.local`)
- Build-Cache (CMakeCache.txt) automatisch von ESPHome bereinigt (Framework-Update)
- Flash-Befehl: `docker exec esphome esphome run /config/hlk-ld2450-esp32.yaml --no-logs --device 192.168.178.187`

### v1.7 (2026-05-08)
- Board-Wechsel: defektes ESP32-Board durch neues ersetzt
- Diagnose per Monitoring: neues Board mit identischer Firmware stabil (1 Drop/3h, 10s Erholung); altes Board: Drops bis Stunden, keine selbstständige Erholung
- Ursache der gesamten Instabilität war das defekte Board — nicht Firmware, Sensor, Netzteil oder Mesh
- Devolo-Mesh (AP-Steering via DEAUTH) verursacht gelegentliche kurze Drops; neues Board erholt sich davon in <30s
- 802.11r (Fast Roaming) in Fritzbox deaktiviert — weniger aggressive DEAUTH-basierte Steuerung
- Unused Substitutionen `desk_timeout`/`desk_timeout_s` entfernt
- MANUELL-Button nutzt jetzt `pc_ip` statt hardcodierter IP

### v1.6 (2026-05-07)
- HTTP Request Timeout von 3s auf 500ms reduziert, watchdog_timeout von 15s auf 3s
- BSSID-Lock entfernt (Devolo Mesh-Roaming macht Single-BSSID kontraproduktiv)

### v1.5 (2026-05-06)
- Framework-Wechsel: ESP-IDF → Arduino
- USB-Flash wegen Framework-Wechsel erforderlich

### v1.4 (2026-05-03)
- Fix: Reguläre Crashes durch Web Server Version 3 (SSE double-free Bug in ESPHome 2026.1.0)
- Ursache: `AsyncEventSourceResponse::deferrable_send_state()` gibt `DeferredEvent`-Pointer auf ungültigen Speicher frei beim Iterieren über Text-Entitäten → `heap_caps_free` Assertion → exception/panic
- Fix: `web_server: version: 2` statt `version: 3` — kein SSE, kein Bug
- Symptom war: Crash immer wenn Web-UI im Browser geöffnet wurde
- Backtrace-Analyse mit `xtensa-esp32-elf-addr2line` genutzt zur Diagnose
- Serial-Monitor-Technik: `stty -hupcl` verhindert DTR-Reset beim Port-Open

### v1.3 (2026-04-27)
- Fix: Wiederholter HTTP POST-Bug — ESP32 sendete alle 30s erneut Suspend nach erstem Send
- Ursache: `no_presence_since_ms = 0` nach HTTP POST → Else-If setzte Timer sofort neu → Bedingung war immer true
- Fix: Neues `suspend_http_sent`-Flag verhindert Wiederholung; Reset nur wenn Person zurückkommt

### v1.2 (2026-04-26)
- NaN-Schutz in Template-Sensor-Lambdas: `isnan()`-Check für `target_count` und Distanzwerte
- Fix: Beim Startup wurden NaN-Werte statt 0.0f zurückgegeben (IEEE754: `NAN < 1` = false)
- Dokumentation: Fallstrick NaN in Lambdas und einmaliger Post-OTA-Crash erklärt

### v1.1 (2026-04-26)
- Distanz-Sensoren als interne `_raw`-Sensoren umgebaut
- Template-Sensoren mit `target_count`-Gating gegen veraltete Stale-Werte
- Fix: `Anzahl Personen gesamt=1` aber `dist2=1760mm` (stale) wurde fälschlich als aktiv angezeigt

### v1.0 (2026-04-20)
- Initiales Setup
- ESP32 + HLK-LD2450 Integration
- PC Suspend Service (Flask)
- 2m Distanz-Trigger
- Multi-Target Support
- Systemd Service Integration

## Support & Weiterentwicklung

### Bekannte Issues

1. **Still-Target-Detection** nicht perfekt → Empfindlichkeit in App anpassen
2. **Phantom-Targets** bei Reflexionen → Ignore Zones setzen

### Fallstricke

#### NaN in Sensor-Lambdas (IEEE754)

Sensor-`state` ist beim Startup `NAN` bis zum ersten UART-Frame. IEEE754-Vergleiche mit NaN sind **immer false**:

```cpp
if (NAN < 1)        // false → kein early return!
if (NAN <= 0)       // false → Bereich-Check greift nicht!
if (NAN > 6000)     // false → Bereich-Check greift nicht!
```

**Konsequenz:** Lambdas geben NaN zurück statt 0.0f. Das verursacht keinen direkten Crash (Xtensa-CPU konvertiert NaN→0 bei float-to-int), aber falsches logisches Verhalten.

**Fix:** Immer `isnan()` explizit prüfen:
```cpp
float tc = id(target_count).state;
if (isnan(tc) || tc < 1) return 0.0f;
float d = id(dist1_raw).state;
if (isnan(d) || d <= 0 || d > 6000) return 0.0f;
```

#### Einmaliger Post-OTA Crash (exception/panic)

Nach einem OTA-Flash kann der ESP32 einmalig mit `exception/panic` neu starten (Uptime ~60s). Ursache: NVS-Partition wird beim ersten Boot mit neuen Sensor-Hashes beschrieben (Sensor-IDs haben sich durch Umbenennung geändert). Nach dem zweiten Boot läuft der ESP stabil. **Kein weiterer Handlungsbedarf wenn der ESP danach stabil läuft.**

Erkennungszeichen: `Letzter Reset-Grund: exception/panic` direkt nach OTA, danach keine weiteren Crashes.

#### Web Server Version 3 — SSE Double-Free Bug (ESPHome 2026.1.0, behoben ab 2026.10.2?)

**Historisch:** Web Server Version 3 war in ESPHome 2026.1.0 defekt!**

`web_server: version: 3` nutzt Server-Sent Events (SSE) über `AsyncEventSource`. In ESPHome 2026.1.0 gab es einen double-free Bug in `AsyncEventSourceResponse::deferrable_send_state()` (web_server_idf.cpp:804): Beim Iterieren über Entitäten (speziell Text-Entitäten) wurde ein `DeferredEvent`-Pointer auf ungültigen Speicher freigegeben → `heap_caps_free` Assertion → `exception/panic`.

**Symptom (war):** Crash jedes Mal wenn jemand die Web-UI öffnet. `Letzter Reset-Grund: exception/panic`. Heap scheinbar gesund (kein Low-Memory). Backtrace zeigt:
```
assert failed: heap_caps_free heap_caps_base.c:80
  → operator delete(DeferredEvent*)
  → AsyncEventSourceResponse::deferrable_send_state()
  → ListEntitiesIterator::on_sensor()
  → WebServer::loop()
```

**Stand ESPHome 2026.10.2 (2026-11-05):** Version 3 auf beide Geräte geflasht und je 2 Minuten per Ping überwacht — kein Crash, beide Geräte stabil. Der Bug scheint in einer Zwischenversion behoben worden zu sein. **Hinweis:** Dieser Test öffnete keine Browser-Verbindung (SSE wurde nicht aktiv getriggert). Für vollständige Bestätigung Browser-Test durchführen.

**Aktueller Stand (2026-11-16):** `version: 2` wird verwendet (Revert). Browser-SSE-Test hatte bestätigt dass der Double-Free-Bug in ESPHome 2026.10.2 noch vorhanden ist — Gerät crasht beim Öffnen der Web-UI. Version 2 nutzt Polling statt SSE und ist stabil.

```yaml
web_server:
  port: 80
  version: 2   # Stabil; v3 crasht noch immer bei Browser-Verbindung (2026-11-16)
```

#### js_url in web_server ersetzt das gesamte ESPHome-Frontend

**Symptom:** Nach `web_server: js_url: /pfad` zeigt die Web-UI gar nichts (leere Seite) oder nur das injizierte Element, ESPHome-Controls fehlen komplett.

**Ursache:** `js_url` in der ESPHome `web_server:`-Konfiguration ersetzt den Zeiger auf das CDN-Script komplett. Statt `<script src="https://oi.esphome.io/v2/www.js">` enthaelt die HTML danach nur `<script src="/pfad">`. Das ESPHome-Frontend (das `<esp-app>` Custom Element definiert und alle Controls rendert) wird nie geladen. Das eigene JS laeuft, aber in einem leeren Body ohne funktionierenden DOM-Baum.

**Fix:** `js_url` aus der YAML entfernen. Download-Links oder andere Zusatz-Funktionen ueber eigene URL-Endpunkte anbieten (z.B. `/downloads`-Seite), nicht ueber JS-Injection in die ESPHome-UI.

```yaml
# FALSCH: ersetzt ESPHome-Frontend komplett!
web_server:
  port: 80
  version: 2
  js_url: /mein-script.js

# RICHTIG: kein js_url, stattdessen eigene Endpunkte
web_server:
  port: 80
  version: 2
```

Eigene Handler (z.B. `/downloads`, `/dl`) koennen per `register_download_handlers()` in `on_boot` registriert werden und laufen unabhaengig von der ESPHome-UI.

#### `update_interval` gilt NICHT fuer binary_sensor.template

`sensor.template` unterstuetzt `update_interval`. `binary_sensor.template` aber NICHT — ESPHome wirft einen Config-Fehler:

```
[update_interval] is an invalid option for [binary_sensor.template]
```

**Workaround:** Rate-Limiting per statischer millis()-Variable in der Lambda:

```cpp
static uint32_t last_run = 0;
static bool last_result = false;
uint32_t now = millis();
if ((now - last_run) < 500) return last_result;
last_run = now;
// ... eigentliche Logik ...
last_result = ergebnis;
return ergebnis;
```

Das haelt die Lambda weiterhin im Main-Loop aktiv, aber der eigentliche Code laeuft nur alle 500ms.

#### Ungenutzte Sensor-Deklarationen im ld2450-Block verursachen Heap-Leak

**Symptom:** ESP crasht nach ~44 Sekunden, Heap sinkt rasch (~57 KB/44s), `Heap Frei`-Sensor zeigt kontinuierlichen Abstieg.

**Ursache:** Der ld2450-ESPHome-Treiber alloziert fuer jeden **deklarierten** Sensor (x, y, speed, resolution, angle) bei jedem eingehenden UART-Frame (~2,5 Hz) Speicher. Sensoren die deklariert aber `internal: true` sind und nirgendwo referenziert werden, bekommen dennoch Speicher alloziert — und dieser wird nicht zuverlaessig freigegeben.

**Fix:** Alle ungenutzten Sensor-Deklarationen aus den target-Bloecken entfernen. Nur Sensoren deklarieren, die tatsaechlich verwendet werden:

```yaml
# FALSCH: x/y deklariert aber nie referenziert → Leak
target_1:
  distance:
    id: dist1_raw
    internal: true
  x:
    id: x1
    internal: true   # Heap-Leak!
  y:
    id: tgt_y1
    internal: true   # Heap-Leak!

# RICHTIG: nur distance, da nur dist1_raw verwendet wird
target_1:
  distance:
    id: dist1_raw
    internal: true
```

**Regel:** Im ld2450-Block nur Sensoren deklarieren, die per `id: ...` an anderer Stelle in der YAML referenziert werden.

#### idedata-Datei root-owned blockiert esphome run nach erfolgreichem Build

**Symptom:** `esphome run` bricht nach `[SUCCESS]` mit `PermissionError: Permission denied: '/config/.esphome/idedata/radar-sensor.json'` ab. Der Build war erfolgreich, die `firmware.factory.bin` liegt fertig im Build-Verzeichnis.

**Ursache:** Wenn der Build vorher einmal via Docker (als root) lief, gehoert die `idedata/`-Datei root. Der venv-esphome (als User `schorsch`) kann sie nicht ueberschreiben.

**Workaround:** Firmware direkt mit esptool flashen, da die Binary bereits kompiliert ist:

```bash
/home/schorsch/venvs/esphome/bin/esptool --chip esp32 --port /dev/ttyUSB0 --baud 460800 \
  write-flash 0x0 /home/schorsch/esphome/config/.esphome/build/radar-sensor/.pioenvs/radar-sensor/firmware.factory.bin
```

**Dauerloesung:** idedata via Docker loeschen, dann neu bauen:

```bash
docker exec esphome rm -f /config/.esphome/idedata/radar-sensor.json
```

#### Backtrace dekodieren

Bei `exception/panic` gibt der ESP32 beim Neustart eine Backtrace auf Serial aus. Dekodieren mit:

```bash
ELF=/home/schorsch/esphome/config/.esphome/build/radar-sensor/.pioenvs/radar-sensor/firmware.elf
TOOL=/home/schorsch/.platformio/packages/toolchain-xtensa-esp-elf/bin/xtensa-esp32-elf-addr2line

for addr in 0x400xxxxx 0x400yyyyy; do
  $TOOL -e $ELF -f -C $addr
done
```

Serial-Capture ohne ESP32-Reset (Linux DTR-Problem umgehen):

```bash
stty -F /dev/ttyUSB0 raw speed 115200 -hupcl cs8 -parenb -cstopb
cat /dev/ttyUSB0 >> /tmp/esp32_log.txt &
```

**Wichtig:** Normales `cat /dev/ttyUSB0` oder `screen` triggern einen Reset (DTR wird beim Port-Open kurz gesetzt). Der obige `stty -hupcl` Trick minimiert das Problem.

### TODO

- [ ] Wake-on-LAN Integration
- [ ] MQTT Support
- [ ] Zonen-basierte Automatisierung
- [ ] Grafana Dashboard
- [ ] Presence-History Logging
- [ ] Bluetooth-Sicherheit verbessern

## Kontakt & Dokumentation

- **ESPHome Docs:** https://esphome.io
- **LD2450 Datasheet:** http://www.hlktech.net/
- **HLKRadarTool:** Play Store / App Store
- **ESPHome LD2450 Component:** https://esphome.io/components/sensor/ld2450.html

---

**Zuletzt aktualisiert:** 2026-11-16  
**System läuft auf:** Arch Linux (Kernel 6.x)  
**Hostname:** DASNEST  
**User:** schorsch