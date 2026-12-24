# Acer projector RS232 control & lamp hours (ESPHome)

Controls an **Acer projector over RS232** (9600 8N1) with a D1 mini and a MAX3232 module, and reads the **lamp state and lamp hours**.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* Power on / off buttons, lamp status (on/off), **lamp hours** (periodic query `* 0 Lamp ?`)
* Raw response text sensor for debugging

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities from my installation (entity names in Czech).*

## Wiring
D1 mini UART TX/RX → MAX3232 TTL side → projector RS232 (DB9: pin 2 RX, 3 TX, 5 GND).

## Commands used (Acer RS232 protocol)
| Command | Meaning |
|---|---|
| `* 0 Lamp ?\r` | lamp state → `LAMP 1` / `LAMP 0` |
| `* 0 Lamp\r` | lamp hours |
| `* 0 IR 001\r` / `* 0 IR 002\r` | power on / off |

## More projects by ZetorX

* [bosch-oven-dbus-esphome](https://github.com/HonzaZerak/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/HonzaZerak/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/HonzaZerak/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [opentherm-boiler-esphome](https://github.com/HonzaZerak/opentherm-boiler-esphome) – OpenTherm gas boiler control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/HonzaZerak/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/HonzaZerak/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/HonzaZerak/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/HonzaZerak/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [well-level-modbus-esphome](https://github.com/HonzaZerak/well-level-modbus-esphome) – Well water level & volume (RS485 Modbus)
* [robot-vacuum-door-servo-esphome](https://github.com/HonzaZerak/robot-vacuum-door-servo-esphome) – Servo door for a robot vacuum house
* [electricity-meter-dlms-esphome](https://github.com/HonzaZerak/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)

## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Ovládání projektoru Acer přes RS232 a čtení hodin lampy (D1 mini + MAX3232).
