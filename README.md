# ☀️ Advanced Solar Tracker for Home Assistant

🇬🇧 **English** · 🇩🇪 [Deutsch](README.de.md)

Single-axis sun tracking for wall-mounted PV panels: a Home Assistant blueprint calculates the optimal tilt angle from the sun's position, an ESP32 with a relay module drives two 12 V linear actuators, and a second ESP32 with an MPU6050 measures the real angle at the panel.

[![Buy me a coffee](https://img.shields.io/badge/☕_Buy_me_a_coffee-PayPal-00457C?logo=paypal&logoColor=white)](https://www.paypal.me/Armin984)

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/create-link/?redirect=blueprint_import&blueprint_url=https%3A%2F%2Fgithub.com%2FArmin-89%2Fadvanced-solar-tracker%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fadvanced_solar_tracker.yaml)

| Part | Version | Folder |
|---|---|---|
| HA blueprint "Advanced Solar Tracker" | v1.6.24 | [`blueprints/automation/`](blueprints/automation/) |
| ESPHome PV Tracker (relay ESP) | v1.7.0 | [`esphome/`](esphome/) |
| ESPHome angle sensor "Winkelmesser" (MPU6050) | v1.1.0 | [`esphome/`](esphome/) |
| Dashboard tile (button-card) | – | [`dashboard/`](dashboard/) |

> 🗣️ **Language note:** The blueprint's input fields, push notifications, logbook entries and the CHANGELOG are in German. This README explains everything you need to set it up; a browser translator helps with the in-app texts.

---

## 🔧 Features

- **Sun tracking** via `sun.sun`, using the formula for a horizontal tilt axis on a wall: `atan(tan(elevation) · cos(azimuth difference))`
- **Two operating modes:** ESP32 degree mode (target angle in degrees is sent to the ESP, which regulates against the angle sensor itself) or classic cover % mode with an anchor point table
- **Priority system 0–7:** severe weather, wind, rain (with rain cleaning), frost, automation off, evening, tracking
- **Morning zeroing** back to the wall, postponed during frost/rain/storm and caught up automatically
- **Park angle** and **adaptive park angle** (adjusts itself to the season)
- **Smooth evening lowering** (optional), linear to the remaining PV power, with a ratchet against oscillation
- **Self-learning anchor points** (10°–60°) as a fallback if the angle sensor fails
- **Efficiency calculation** with POA irradiance, bifacial bonus and temperature correction; push notification on soiling or overheating
- **Relay safety:** forced shutdown, watchdog, relays off on HA restart
- Push notifications and logbook (optional)

Full details are in the blueprint description inside Home Assistant and in the [CHANGELOG](CHANGELOG.md) (German).

---

## 🛠️ Hardware (reference build)

| Component | Details |
|---|---|
| PV modules | 3× bifacial 440 Wp (1.722 × 1.134 m), wall-mounted, one tilt axis |
| Angle range | mechanically 3° (wall) to 62° |
| Actuators | 2× 12 V linear actuator on the same axis, gas spring for load relief |
| Control ESP | ESP32-C3 SuperMini + 4-channel relay module with optocoupler (GPIO4/5 = actuator 1 UP/DOWN, GPIO6/7 = actuator 2 UP/DOWN, 200 ms interlock) |
| Angle sensor | separate ESP32-C3 on the panel with MPU6050 (I²C GPIO8/9, status LED GPIO10) |
| Power supply | 12 V PSU (at least 10 A recommended) + step-down converter to 5 V |
| Weather (optional) | weather station with solar irradiance in W/m², rain sensor, wind, outdoor temperature |

> ⚠️ Mains voltage and moving mechanics: build at your own risk. Secure the end positions mechanically and never twist the PV modules.

---

## 📦 Installation

### 1. Create helpers in Home Assistant
*Settings → Devices & services → Helpers*

- `input_boolean.nullung_ausstehend` ("zeroing pending", required, keep this exact entity ID)
- an `input_text` for the logbook (max. 255 characters)
- an `input_boolean` or `switch` for "automation on/off"
- optionally six `input_number` helpers as anchor points 10°…60° (0–100, step 1, unit %)

Important: the location is taken from `zone.home`, so latitude and longitude in HA must be correct.

### 2. Import the blueprint
Click the button above, or in HA go to *Settings → Automations & scenes → Blueprints → Import blueprint* and paste this URL:

```
https://github.com/Armin-89/advanced-solar-tracker/blob/main/blueprints/automation/advanced_solar_tracker.yaml
```

Then create an automation from it and fill in the fields. Enter decimal numbers with a **dot**.

### 3. Flash the ESPHome devices
1. Copy `esphome/secrets.yaml.example` to `secrets.yaml` and enter your own Wi-Fi credentials, API keys and OTA passwords.
2. Add `pv_tracker.yaml` and `winkelmesser.yaml` in the ESPHome dashboard and flash them.
3. Calibrate the end positions and full travel time on the PV Tracker.

### 4. Dashboard tile (optional)
Requires [button-card](https://github.com/custom-cards/button-card) from HACS. Paste the contents of [`dashboard/tracker-kachel.yaml`](dashboard/tracker-kachel.yaml) as a manual card and adjust the entities.

---

## ☕ Support

Do you like the project and does it save you energy? I'd be happy about a coffee: [paypal.me/Armin984](https://www.paypal.me/Armin984). Completely voluntary, the project stays free.

---

## 📄 License

[MIT](LICENSE). Developed by Armin-89 with support from Claude (Anthropic).
