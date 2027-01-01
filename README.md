# Open-Source Smart Garage Door Controller (`GarageDoor-C3 Eco`)

An ultra-low-cost, 100% local, zero-soldering, all-in-one smart garage door controller for **LiftMaster / Chamberlain Security+ 2.0** openers (Yellow Learn button), powered by **`ESP32-C3FH4`** + **ESPHome** + [`ratgdo/esphome-ratgdo`](https://github.com/ratgdo/esphome-ratgdo) and **Home Assistant** — with **zero cloud dependency** and **zero monthly subscription**.

> **Disclaimer**: This is an independent DIY open-source hardware/firmware project for personal and educational use. It is **not affiliated with, endorsed by, or associated with** Chamberlain Group, LiftMaster, MyQ, or Tesla.

---

## Highlights

- **All-in-One JLCPCB Economic PCBA (~$9.67/board for 5 pcs)**: Uses the bare **`ESP32-C3FH4`** (`C2858491`, built-in 4MB Flash + native USB-C) + 2.4GHz ceramic chip antenna (`RFECA3216060A1T`, `C127620`) + Basic library passives, avoiding JLCPCB's `Standard Only` module surcharge.
- **Zero Soldering, Zero Extra Dev Boards**: Arrives fully assembled — plug in USB-C, flash ESPHome, connect 3 wires (`RED / WHT / BLK`), done.
- **Compact `58 × 40 mm` Footprint**: 4× M2.5 mounting holes, native USB-C port, `RST` & `BOOT` tactile buttons, and a 3-pin 5.0mm screw terminal (`RED / WHT / BLK`).
- **100% Local Home Assistant Control**: Full bidirectional Security+ 2.0 — open/close door, live door position, opener light, remote lock, wall button, motion, and infrared obstruction sensor.

---

## Repository Contents

- `hardware_c3_eco/garagedoor_c3_eco.kicad_pro` & `.kicad_pcb` — KiCad 10 source project (DRC verified: 0 errors, 0 unconnected).
- `hardware_c3_eco/production/garagedoor_c3_eco_gerber.zip` — Ready-to-upload JLCPCB Gerber + Excellon drill package.
- `hardware_c3_eco/production/JLCPCB_BOM.csv` — JLCPCB Economic PCBA Bill of Materials (with verified LCSC part numbers).
- `hardware_c3_eco/production/JLCPCB_CPL.csv` — Pick-and-Place centroid file.
- `firmware/garagedoor-c3-eco.yaml` — Ready-to-flash ESPHome configuration (`ESP32-C3`, native USB-C, `GPIO4=TX`, `GPIO5=RX`, `GPIO6=OBST inverted: true`).
- `firmware/secrets.yaml.example` — Template for Wi-Fi and API encryption key.

---

## Ordering from JLCPCB (Economic PCBA)

1. Upload `hardware_c3_eco/production/garagedoor_c3_eco_gerber.zip` to [JLCPCB](https://jlcpcb.com/).
2. Enable **PCB Assembly**:
   - **PCBA Type**: **`Economic`**
   - **Assembly Side**: **`Top Side`**
   - **PCBA Qty**: `5` (or `2` for prototyping)
3. Upload `hardware_c3_eco/production/JLCPCB_BOM.csv` and `hardware_c3_eco/production/JLCPCB_CPL.csv`.
4. Verify alignment on JLCPCB's 3D preview (`U1` Pin 1 dot at top-left, `J1` USB-C flush with left edge, `J2` screw terminal wire entries facing bottom edge) and place your order.

---

## Wiring to LiftMaster Security+ 2.0 Opener

> **Safety First**: Unplug the garage door opener from AC power before wiring. Connect all 3 wires **in parallel** with the existing wall-button and safety-sensor wires (keep existing wires connected).

| Board Terminal (`J2`) | LiftMaster Terminal | Signal |
| :--- | :--- | :--- |
| **RED** | **RED** (Wall Control) | Security+ 2.0 Data Bus (`CTRL`) |
| **WHT** | **WHITE** (either White terminal) | Common Ground (`GND`) |
| **BLK** | **BLACK / GRAY** (Safety Sensor) | Obstruction Sensor Pulse (`OBST`) |

Power the board via any standard 5V USB-C power adapter.

---

## Flashing Firmware (ESPHome)

1. Copy the secrets template and fill in your Wi-Fi & encryption key (**never commit `secrets.yaml`**):
   ```bash
   cp firmware/secrets.yaml.example firmware/secrets.yaml
   ```
2. Connect the board via USB-C and flash with [ESPHome](https://esphome.io/):
   ```bash
   esphome run firmware/garagedoor-c3-eco.yaml
   ```
   *(If your board is blank or doesn't enter bootloader automatically, hold `BOOT`, tap `RST`, then release `BOOT`.)*
3. Add the device in Home Assistant (**Settings → Devices & services → ESPHome**) using your `api_encryption_key`.

---

## Credits & License

- Firmware powered by [ESPHome](https://esphome.io/) and [`ratgdo/esphome-ratgdo`](https://github.com/ratgdo/esphome-ratgdo).
- Hardware design, KiCad files, and configuration templates are licensed under the **MIT License** — see [LICENSE](LICENSE).
