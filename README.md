# Acer projector → Home Assistant: RS232 control & lamp hours (ESPHome)

Controls an **Acer projector over RS232** (tested only with the **Acer H6523BPD** – other Acer projectors with RS232 may use the same commands, but this is not verified) (9600 8N1) with a D1 mini and a MAX3232 module, and reads the **lamp state and lamp hours**.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* Power on / off buttons, lamp status (on/off), **lamp hours** (periodic query `* 0 Lamp ?`)
* Raw response text sensor for debugging

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

## Hardware used
* **Wemos D1 mini** (ESP8266), powered from a USB charger
* **MAX3232 RS232 ↔ TTL module** with a **DB9 female** connector and a 4-pin header `VCC RXD TXD GND`
  (the common blue board, ~1 €; works at 3.3 V and 5 V – power it from the D1 mini **3V3**)
* RS232 cable from the module to the projector's RS232 port

**RS232 cable (DB9)** – connects the DB9 socket of the MAX3232 module to the projector's RS232 port
(or plug the module straight into the projector if the connectors fit):

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/18/Serial_Cable.jpg/500px-Serial_Cable.jpg" width="360" alt="DB9 serial cable">

*Example of a DB9 serial cable – photo © [David Marsh](https://commons.wikimedia.org/wiki/File:Serial_Cable.jpg), CC BY 2.0.
Check the connector genders: the cable must fit the module's DB9 on one end and the projector's RS232 port on the other.*

## Wiring
![Wiring schematic](docs/wiring.png)

| D1 mini | MAX3232 module |
|---|---|
| 3V3 | VCC |
| G | GND |
| D4 (GPIO2) – UART TX | TXD * |
| D1 (GPIO5) – UART RX | RXD * |

MAX3232 DB9 → projector RS232 (DB9: pin 2 RX, 3 TX, 5 GND).

\* The TXD/RXD labels on these cheap modules are not consistent between makers – if the projector doesn't answer,
just **swap TX and RX** (nothing gets damaged). If it still doesn't answer, use a null-modem cable/adapter between
the module and the projector.

## Commands used (Acer RS232 protocol)
| Command | Meaning |
|---|---|
| `* 0 Lamp ?\r` | lamp state → `LAMP 1` / `LAMP 0` |
| `* 0 Lamp\r` | lamp hours |
| `* 0 IR 001\r` / `* 0 IR 002\r` | power on / off |

## Code
The complete ESPHome firmware is in **[`acer-projector.yaml`](acer-projector.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `acer-projector.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## Home Assistant examples
Dashboard card (power buttons + lamp state):
```yaml
type: entities
title: Projector
entities:
  - binary_sensor.acer_projector_lamp_state
  - sensor.acer_projector_lamp_hours_raw
  - button.acer_projector_power_on
  - button.acer_projector_power_off
```
Switch the projector off when nobody is home:
```yaml
automation:
  - alias: "Projector off when away"
    triggers:
      - trigger: state
        entity_id: zone.home
        to: "0"
    conditions:
      - condition: state
        entity_id: binary_sensor.acer_projector_lamp_state
        state: "on"
    actions:
      - action: button.press
        target:
          entity_id: button.acer_projector_power_off
```

## Troubleshooting
* **No answer from the projector** – swap TX and RX; then try a null-modem adapter.
* **Lamp state never changes** – check that RS232 control is enabled in the projector menu.

## ⚠️ Safety & disclaimer
* Only the RS232 port of the projector is used – nothing inside the projector is opened. **At your own risk.**
* Not affiliated with Acer. "Acer" is a trademark of its owner, used only to describe compatibility.

## More projects by OLAF

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
