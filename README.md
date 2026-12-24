# Acer projector RS232 control & lamp hours (ESPHome)

Controls an **Acer projector over RS232** (9600 8N1) with a D1 mini and a MAX3232 module, and reads the **lamp state and lamp hours**.

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* Power on / off buttons, lamp status (on/off), **lamp hours** (periodic query `* 0 Lamp ?`)
* Raw response text sensor for debugging

## Wiring
D1 mini UART TX/RX → MAX3232 TTL side → projector RS232 (DB9: pin 2 RX, 3 TX, 5 GND).

## Commands used (Acer RS232 protocol)
| Command | Meaning |
|---|---|
| `* 0 Lamp ?\r` | lamp state → `LAMP 1` / `LAMP 0` |
| `* 0 Lamp\r` | lamp hours |
| `* 0 IR 001\r` / `* 0 IR 002\r` | power on / off |

## Author

**ZetorX** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).

---
### 🇨🇿 Česky
Ovládání projektoru Acer přes RS232 a čtení hodin lampy (D1 mini + MAX3232).
