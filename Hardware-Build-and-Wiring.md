# Hardware Build & Wiring (Rev 1.2)

## Pinout Table

| Component | Pin | Pro Micro / Leonardo | Notes |
| :--- | :--- | :--- | :--- |
| **HM-10 BLE** | `VCC` | `3.3V` | Verify module voltage tolerance |
| **HM-10 BLE** | `GND` | `GND` | Common ground |
| **HM-10 BLE** | `TX` | `Pin 0 (RX1)` | Direct connection (3.3V logic read cleanly by 5V MCU) |
| **HM-10 BLE** | `RX` | `Pin 1 (TX1)` via divider | **Mandatory 1 kΩ / 2 kΩ voltage divider** (must measure ≤ 3.35 V) |
| **Haptic Motor** | `SIG` | `Pin 2` | Drive via `2N2222` NPN or N-MOSFET (never direct from GPIO) |
| **Confirm Button** | `NO → GND` | `Pin 3` | Optional momentary pushbutton (`INPUT_PULLUP`, active LOW) |
| **E-Stop Button** | `NO → GND` | `Pin 4` | Optional momentary emergency-stop (`INPUT_PULLUP`, active LOW) |

> **5V Logic Warning:** Connecting ATmega32U4 `TX1` (5V) directly to HM-10 `RX` (3.3V) without the 1 kΩ / 2 kΩ divider can permanently damage the BLE module.

## Editable Hardware Sources & BOM

- **Versioned BOM CSV:** [`hardware/bom-rev1.2.csv`](https://github.com/AtaCanYmc/RubberOtter/blob/main/hardware/bom-rev1.2.csv)
- **Editable Parametric Enclosure (OpenSCAD):** [`hardware/enclosure/rubberotter-enclosure.scad`](https://github.com/AtaCanYmc/RubberOtter/blob/main/hardware/enclosure/rubberotter-enclosure.scad)
- **Pre-exported STLs:** `hardware/enclosure/otter-top.stl` & `ro-bottom.stl`
- **Editable KiCad 8 Schematic:** [`hardware/kicad/rubberotter-rev1.kicad_sch`](https://github.com/AtaCanYmc/RubberOtter/blob/main/hardware/kicad/rubberotter-rev1.kicad_sch)
- **Revision History & Production QC:** [`docs/hardware-revisions.md`](https://github.com/AtaCanYmc/RubberOtter/blob/main/docs/hardware-revisions.md)
