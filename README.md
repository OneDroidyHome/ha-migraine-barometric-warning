# Home Assistant Barometric Migraine Early-Warning Package

A lightweight, database-free Home Assistant package that tracks **3-hour barometric pressure drops**, temperature swings, humidity swings, wind gusts, UV, PM2.5, and lightning strikes to compute a 0-10 migraine weather-risk score and send plain-English heads-up alerts before a storm front hits.

Full build write-up and tuning notes:
**[A weather-based migraine early-warning system in Home Assistant](https://localsmarthomeguide.com/articles/home-assistant-migraine-early-warning-system/)** on [Local Smart Home Guide](https://localsmarthomeguide.com/).

> **Not medical advice.** This does not diagnose or treat anything. It is a personal weather-correlation alert system tuned to one household; talk to a doctor before making medication decisions.

## How it works

1. **Zero-database 3-hour rolling buffers:** Every 15 minutes, three `input_text` helpers store the last 12 readings (12 × 15 min = ~3 hours) for barometric pressure, temperature, and humidity. Survives restarts with no heavy Recorder SQL queries.
2. **0-10 Risk score + plain-English reason:** Every 5 minutes, an automation scores the 3-hour deltas plus live UV, wind gust, PM2.5, and lightning counts, caps the score at 10, sets a label (`Low` / `Moderate` / `High` / `Critical`), and writes a short human-readable factor string (e.g., `"Pressure dropping fast, UV high"`).
3. **Actionable notifications:** 7 AM morning forecast summary, moderate and rapid pressure-drop alerts, storm-front building alerts, 10°F temperature-swing alerts, and high UV / poor air-quality nudges.

## Scoring table

| Signal | Condition | Points |
|---|---|--:|
| Pressure change (inHg / 3h) | falling > 0.10 | +4 |
| | falling 0.06 to 0.10 | +3 |
| | falling 0.04 to 0.06 | +2 |
| | falling 0.02 to 0.04 | +1 |
| | rising > 0.08 | +2 |
| | rising 0.04 to 0.08 | +1 |
| Temperature swing (°F / 3h) | > 14 | +3 |
| | 10 to 14 | +2 |
| | 6 to 10 | +1 |
| Humidity swing (% / 3h) | > 20 | +2 |
| | 12 to 20 | +1 |
| Wind gust | > 20 mph | +1 |
| UV index | > 6 | +1 |
| PM2.5 | > 25 µg/m³ | +1 |
| Lightning | 30+ strikes/1h or 60+/3h | +1 |

## Install

1. Enable packages in your Home Assistant `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Copy [`packages/migraine_warning.yaml`](packages/migraine_warning.yaml) into `/config/packages/migraine_warning.yaml`.
3. Update the sensor entity IDs and `notify.mobile_app_your_phone` target at the top of `packages/migraine_warning.yaml` to match your weather station (tested with a local [WeatherFlow Tempest](https://localsmarthomeguide.com/products/weatherflow-tempest/) + WAQI / local indoor PM2.5 sensor, works with any local barometer such as Ecowitt).
4. Validate your configuration and reload/restart Home Assistant. Allow ~3 hours for the 12-entry rolling buffers to fill.

## Hardware notes

- Works with any Home Assistant barometric pressure sensor (Tempest, Ecowitt, Zigbee/Thread barometer). Local yard stations react much faster than cloud airport feeds.
- If you do not track PM2.5, UV, or lightning, those inputs fail soft to `0` points without breaking the pressure and temperature scoring.
