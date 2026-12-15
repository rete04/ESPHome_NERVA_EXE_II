# Nerva Exe II → Home Assistant (ESP32 + ESPHome)

[Italiano](README.it.md) | **English**

Reads the data of the **Nerva Exe II** electric scooter over Bluetooth Low Energy (battery level, current, temperatures, mileage, range, consumption, charging state and faults) and publishes it to **Home Assistant** using an **ESP32** running **ESPHome**.

> Independent project, **not affiliated with Nerva**. It started from observing how the official app behaves on the author's own scooter. See [Disclaimer](#disclaimer).

## Contents

- [What it does](#what-it-does)
- [Project status](#project-status)
- [Requirements](#requirements)
- [What you need before starting](#what-you-need-before-starting)
- [Installation](#installation)
- [Entities in Home Assistant](#entities-in-home-assistant)
- [Entities that stay valid when the ESP32 is off](#entities-that-stay-valid-when-the-esp32-is-off)
- [How it works](#how-it-works)
- [Data format](#data-format)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Security and privacy](#security-and-privacy)
- [Disclaimer](#disclaimer)
- [Contributing](#contributing)

## What it does

- Connects to the scooter over BLE, pairs using the Bluetooth password and encrypts the link.
- Every 6 seconds it sends the same status request the app sends and decodes the reply.
- Exposes in Home Assistant: battery charge %, state of health (SOH), battery current, BMS current limits, mileage, range, speed, power, consumption, five temperatures, "charging" and "fault" states.
- Provides a switch to free the BLE connection when you want to use the Nerva app.

It is **read-only**: it does not send commands to the scooter (power on, charging, lock).

> **Note:** entity names and comments in the YAML file are in Italian (for example "Carica batteria" for battery charge). The table below gives the English meaning. You can rename them in the YAML; if you do, update the entity IDs in `nerva-ha-templates.yaml` too.

## Project status

| Item | Status |
|---|---|
| Reading data with encryption started manually (button) | Verified on a Nerva Exe II |
| Automatic encryption on every connection (version 1.5) | Being tested |
| Other Nerva models (EXE, Cargo, LIFT) | Not tested |
| Commands to the scooter | Not implemented |

Tested with: ESP32 (`esp32dev`), ESPHome 2026.10 and 2026.11, `esp-idf` framework.

## Requirements

- A **Nerva Exe II** scooter with a working Nerva app.
- A standard **ESP32** board (BLE and Wi-Fi). No sensors or wiring needed.
- **Home Assistant** with the **ESPHome** integration (add-on or standalone).
- A **2.4 GHz** Wi-Fi network reachable from where the ESP32 sits.
- The ESP32 must be **close to the scooter** (a few metres, RSSI better than about -75 dBm) **and** within Wi-Fi range.

## What you need before starting

| Item | Where to find it |
|---|---|
| **Scooter BLE MAC address** | With the *nRF Connect* app (Android/iOS): scan and look for a device named like `EXE2T...`; its address is the MAC. |
| **VIN** (17 characters) | In the vehicle data of the Nerva app or in the scooter documentation. The scooter also sends it in its own BLE packets. |
| **Bluetooth password** (6 digits) | The PIN you type when pairing the scooter with your phone. Check the scooter documentation or ask the dealer. |

The **Nerva app password** (8 characters) is not needed: this project does not send commands.

## Installation

1. **Copy the files** into an ESPHome folder: `nerva-exe2.yaml`, and create `secrets.yaml` from `secrets.example.yaml`.
2. **Fill in `secrets.yaml`** with Wi-Fi, API key, MAC, VIN and Bluetooth password. Generate the API key with `openssl rand -base64 32` (or from the ESPHome dashboard).
3. **Flash the ESP32.** The first time you need a USB cable (or the ESPHome web flasher); later updates go over Wi-Fi.
4. **Add the device in Home Assistant** (Settings → Devices & services → ESPHome), if it is not discovered automatically, using the API key.
5. **First test:** close the Nerva app on your phone, bring the ESP32 close to the scooter (on or charging) and watch the ESP32 logs:
   - the scooter asks for security → "Lo scooter chiede la password Bluetooth: la invio" appears (the log message is in Italian: "The scooter asks for the Bluetooth password: sending it");
   - `auth complete` / `auth success` appears;
   - then `RX ...` lines appear and the sensors in Home Assistant fill in.
6. **On later connections** the firmware requests encryption by itself one second after connecting. If that does not happen, press the **Avvia cifratura BLE** button ("Start BLE encryption", in the device's Diagnostic section).

To **redo the pairing from scratch**, press **Dimentica abbinamento ESP32** ("Forget ESP32 pairing"), then turn the **Connessione BLE** switch off and on.

## Entities in Home Assistant

| Entity (name in the YAML) | Meaning | Unit | Notes |
|---|---|---|---|
| Carica batteria | Battery charge | % | |
| Stato di salute batteria (SOH) | Battery state of health | % | |
| Corrente batteria | Battery current | A | Negative while charging |
| Limite corrente di carica (BMS) | BMS charge current limit | A | |
| Limite corrente di scarica (BMS) | BMS discharge current limit | A | |
| Chilometraggio totale | Total mileage | km | |
| Autonomia stimata | Estimated range | km | |
| Velocità | Speed | km/h | |
| Potenza motore | Motor power | kW | |
| Consumo ultimi 20 km, Consumo medio | Consumption last 20 km, average consumption | kWh | |
| Temperatura batteria / MCU / motore / VCU / veicolo | Battery / MCU / motor / VCU / vehicle temperature | °C | |
| In carica | Charging | on/off | Derived from current (< -1 A) |
| Guasto | Fault | on/off | From the fault bits of the packet |
| Connesso | Connected | on/off | BLE link active |
| Pacchetti validi | Valid packets | counter | Diagnostic |
| Connessione BLE | BLE connection | switch | Turn off to use the Nerva app |
| Avvia cifratura BLE, Dimentica abbinamento ESP32 | Start BLE encryption, Forget ESP32 pairing | buttons | Diagnostic |

## Entities that stay valid when the ESP32 is off

When the ESP32 is off or off the network, Home Assistant marks its entities as *unavailable*; the firmware cannot prevent that. The `nerva-ha-templates.yaml` file creates template entities that always return a valid value (0 for numbers, off for states).

1. Copy its contents under `template:` in `configuration.yaml` (or save it as a package).
2. Check that the source IDs (`sensor.nerva_exe_ii_...`) match your entities and fix them if needed.
3. Reload the templates.

With the fallback to 0, history records 0 while the ESP32 is off. Total mileage instead keeps the last known value, so it is not read as a counter reset.

## How it works

**Scooter GATT services**

| Service | Characteristic | Properties | Use |
|---|---|---|---|
| `0xFFF0` | `0xFFF1` | read, notify | Scooter replies |
| `0xFFF0` | `0xFFF2` | read, write | Requests |

**Sequence**

1. The ESP32 connects and the scooter requests security.
2. The ESP32 answers with the Bluetooth password (`io_capability: keyboard_only`, `auth_req_mode: bond_mitm`) and the pairing is stored.
3. On later connections **the scooter no longer requests security and ESPHome does not encrypt by itself**: without encryption the scooter does not answer. So the firmware explicitly requests encryption (`esp_ble_set_encryption`) one second after connecting, and again if no data arrives for 20 seconds.
4. Every 6 seconds it writes the request packet to `FFF2` and receives the status packet as a notification on `FFF1`.
5. Notifications may arrive split or merged: the firmware reassembles them by looking for the `SZHY` header and using the length byte, and discards packets with a wrong checksum.

## Data format

Every packet starts with ASCII `SZHY` (`53 5A 48 59`), then type (1 byte), total length (1 byte), three zero bytes and the content. The last byte is the **checksum**: the sum of all previous bytes, modulo 256.

**Status request** (30 bytes, every 6 s):

```
53 5A 48 59 01 | 1E | 00 00 00 | 46 | VIN (17 ASCII characters) | 01 02 | checksum
```

`01 02` is the Exe II model code. The app also uses other codes (`01 01` EXE, `01 03` Cargo, `01 04` LIFT), never tested.

**Status packet** (type `0x02`, 139 bytes). Positions are counted from zero at the start of the packet; multi-byte values are little-endian:

| Byte | Content | Formula |
|---|---|---|
| 10 | MCU temperature | value − 40 °C |
| 11 | Motor temperature | value − 40 °C |
| 12 | Speed | km/h |
| 14 | MCU power | value / 10 kW |
| 15 | Battery temperature | value − 40 °C |
| 16 | VCU temperature | value − 40 °C |
| 17 | Vehicle temperature | value − 40 °C |
| 20–21 | Discharge current limit (BMS) | value / 10 A |
| 24 | Battery charge | % |
| 25 | SOH | % |
| 26–27 | Charge current limit (BMS) | value / 10 A |
| 28–29 | Battery current | value / 10 − 300 A (negative while charging) |
| 30–32 | Total mileage | value / 10 km |
| 33–34 | Range | value / 10 km |
| 35 | Consumption last 20 km | value / 10 kWh |
| 36 | Average consumption | value / 10 kWh |
| 37 | Fault bits | bits 0–6: VCU, MCU, display, DCDC, OBC, ABS, BMS |

The values were compared against what the Nerva app shows, except speed, power and the fault bits (verified only with the scooter stationary). Byte 18 is a second temperature that has not been identified. Detailed fault codes are present in the packet but not decoded.

The scooter also sends type `0x01` packets (31 bytes) with the VIN and text with module firmware versions: the firmware receives and ignores them.

## Troubleshooting

| Symptom | What to check |
|---|---|
| `Connection open error, status=133` / `rsn 0x3e` | Signal too weak or scooter off: move the ESP32 closer (look for `RSSI` in the `Found device` line). |
| `auth fail reason=80` | Pairing fails: check `nerva_passkey` in `secrets.yaml` and that `io_capability: keyboard_only` and `auth_req_mode: bond_mitm` are active. |
| It connects, you see `TX` but no `RX` | Encryption is not active: press **Avvia cifratura BLE** and look for `esp_ble_set_encryption -> 0` and `auth success`. If that fails, press **Dimentica abbinamento ESP32** and retry. |
| It never connects | Close the Nerva app on the phone: the scooter probably accepts only one connection at a time. |
| The ESP32 cannot find Wi-Fi | It needs a 2.4 GHz network; move it closer to the router and use a power supply of at least 1 A. |
| Buttons do not appear in Home Assistant | The device must have connected with the new firmware: check the version on the device card and reload the ESPHome integration. |
| High `Unsuccessful boot attempts` in the log | Too many quick restarts: after 10 the ESP32 enters safe mode. Leave it powered for a few minutes. |

For connection details set `logger: level: VERBOSE` and uncomment the per-component levels in the YAML file.

## Limitations

- Read-only, no commands.
- Only one BLE client at a time: while the ESP32 is connected the Nerva app on your phone may not connect. Use the **Connessione BLE** switch.
- The ESP32 must be within Bluetooth range of the scooter and within Wi-Fi range.
- The data format was derived from observation and is not documented by Nerva: a scooter firmware update could change it.
- It is not clear whether pairing the ESP32 replaces the phone's pairing: after the first test, check that the Nerva app still connects.

## Security and privacy

- **Never publish `secrets.yaml`**: it contains VIN, Bluetooth password, API key and Wi-Fi. The included `.gitignore` excludes it.
- The VIN identifies your vehicle: do not paste it into issues, logs or screenshots (it appears in the `TX` log lines at startup with DEBUG logging).
- OTA updates are encrypted with the API key, with no separate password.

## Disclaimer

- Unofficial project, **not affiliated with or approved by Nerva**. Names and trademarks belong to their respective owners.
- Use it only on **your own** vehicle and at your own risk: the software is provided without warranty.
- Do not send commands to the scooter "by trial and error": charging is managed by the BMS and a wrong command can affect the battery.
- The data does not replace the dashboard and must not be used for safety decisions.

## Contributing

Reports and improvements are welcome, in particular: tests on other models, decoding of fault codes, speed and power while riding, and commands (only if fully understood). When opening an issue, attach the log (without VIN and passwords) and the ESPHome version.

## License

To be chosen (for example MIT). Add a `LICENSE` file before publishing.
