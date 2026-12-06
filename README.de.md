# ☀️ Advanced Solar Tracker für Home Assistant

🇬🇧 [English](README.md) · 🇩🇪 **Deutsch**

Einachsige Sonnennachführung für wandmontierte PV-Module: Ein Home-Assistant-Blueprint berechnet den optimalen Neigungswinkel aus dem Sonnenstand, ein ESP32 mit Relaismodul fährt zwei 12-V-Linearantriebe, ein zweiter ESP32 mit MPU6050 misst den echten Winkel am Panel.

[![Spendier mir einen Kaffee](https://img.shields.io/badge/☕_Kaffee_spendieren-PayPal-00457C?logo=paypal&logoColor=white)](https://www.paypal.me/Armin984)

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/create-link/?redirect=blueprint_import&blueprint_url=https%3A%2F%2Fgithub.com%2FArmin-89%2Fadvanced-solar-tracker%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fadvanced_solar_tracker.yaml)

| Teil | Version | Ordner |
|---|---|---|
| HA-Blueprint „Advanced Solar Tracker" | v1.6.24 | [`blueprints/automation/`](blueprints/automation/) |
| ESPHome PV Tracker (Relais-ESP) | v1.7.0 | [`esphome/`](esphome/) |
| ESPHome Winkelmesser (MPU6050) | v1.1.0 | [`esphome/`](esphome/) |
| Dashboard-Kachel (button-card) | – | [`dashboard/`](dashboard/) |

---

## 🔧 Funktionen

- **Sonnen-Tracking** über `sun.sun` mit der Formel für eine horizontale Kippachse an der Wand: `atan(tan(Elevation) · cos(Azimut-Differenz))`
- **Zwei Betriebsarten:** ESP32-Grad-Modus (Zielwinkel in Grad an den ESP, der selbst gegen den Winkelsensor regelt) oder klassischer Cover-%-Modus mit Ankerpunkt-Tabelle
- **Prioritätssystem 0–7:** Unwetter, Wind, Regen (mit Regenreinigung), Frost, Automatik aus, Abend, Tracking
- **Morgen-Nullung** an die Wand, bei Frost/Regen/Sturm verschoben und automatisch nachgeholt
- **Parkwinkel** und **adaptiver Parkwinkel** (passt sich selbst an die Jahreszeit an)
- **Weiches Abend-Absenken** (optional) linear zur Restleistung, mit Ratsche gegen Pendeln
- **Selbstlernende Ankerpunkte** (10°–60°) als Notlauf, falls der Winkelsensor ausfällt
- **Effizienz-Berechnung** mit POA-Einstrahlung, Bifazial-Bonus und Temperaturkorrektur, Push bei Verschmutzung oder Überhitzung
- **Relais-Sicherheit:** Zwangsabschaltung, Watchdog, Relais aus bei HA-Neustart
- Push-Nachrichten und Logbuch (optional)

Alle Details stehen in der Beschreibung des Blueprints in Home Assistant und im [CHANGELOG](CHANGELOG.md).

---

## 🛠️ Hardware (Referenzaufbau)

| Bauteil | Details |
|---|---|
| PV-Module | 3× bifazial 440 Wp (1,722 × 1,134 m), Wandmontage, eine Kippachse |
| Winkelbereich | mechanisch 3° (Wand) bis 62° |
| Antriebe | 2× 12-V-Linearantrieb auf derselben Achse, Gasdruckfeder zur Entlastung |
| Steuer-ESP | ESP32-C3 SuperMini + 4-Kanal-Relaismodul mit Optokoppler (GPIO4/5 = Antrieb 1 AUF/AB, GPIO6/7 = Antrieb 2 AUF/AB, Interlock 200 ms) |
| Winkelmesser | eigener ESP32-C3 am Panel mit MPU6050 (I²C GPIO8/9, Status-LED GPIO10) |
| Versorgung | 12-V-Netzteil (mind. 10 A empfohlen) + Step-down auf 5 V |
| Wetter (optional) | Wetterstation mit Sonneneinstrahlung in W/m², Regensensor, Wind, Außentemperatur |

> ⚠️ Netzspannung und bewegte Mechanik: Aufbau auf eigene Gefahr. Endlagen mechanisch absichern, PV-Module nie verwinden.

---

## 📦 Installation

### 1. Helfer in Home Assistant anlegen
*Einstellungen → Geräte & Dienste → Helfer*

- `input_boolean.nullung_ausstehend` (Pflicht)
- ein `input_text` für das Logbuch (max. 255 Zeichen)
- ein `input_boolean` oder `switch` für „Automatik ein/aus"
- optional sechs `input_number` als Ankerpunkte 10°…60° (0–100, Schritt 1, Einheit %)

Wichtig: Der Standort kommt aus `zone.home`. Breiten- und Längengrad in HA müssen also stimmen.

### 2. Blueprint importieren
Auf den Button oben klicken, oder in HA unter *Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren* diese Adresse einfügen:

```
https://github.com/Armin-89/advanced-solar-tracker/blob/main/blueprints/automation/advanced_solar_tracker.yaml
```

Danach daraus eine Automation erstellen und die Felder ausfüllen. Dezimalzahlen mit **Punkt** eingeben.

### 3. ESPHome-Geräte flashen
1. `esphome/secrets.yaml.example` nach `secrets.yaml` kopieren und eigene WLAN-Daten, API-Schlüssel und OTA-Passwörter eintragen.
2. `pv_tracker.yaml` und `winkelmesser.yaml` im ESPHome-Dashboard anlegen und flashen.
3. Endlagen und Volllaufzeit am PV Tracker kalibrieren.

### 4. Dashboard-Kachel (optional)
Benötigt [button-card](https://github.com/custom-cards/button-card) aus HACS. Inhalt von [`dashboard/tracker-kachel.yaml`](dashboard/tracker-kachel.yaml) als manuelle Karte einfügen und Entitäten anpassen.

---

## ☕ Unterstützen

Dir gefällt das Projekt und es spart dir Strom? Über einen Kaffee freue ich mich: [paypal.me/Armin984](https://www.paypal.me/Armin984). Freiwillig, das Projekt bleibt kostenlos.

---

## 📄 Lizenz

[MIT](LICENSE). Entwickelt von Armin-89 mit Unterstützung von Claude (Anthropic).
