# Troubleshooting & FAQ

### Commands return `ACK code 4` (`ERR_SAFETY_BLOCKED`)
The firmware boots in `SAFETY_PASSIVE` by default (`SAFE_MODE_DEFAULT=1`). Press the physical **Confirm** button on **Pin 3** or send `safety arm` over trusted USB Serial.

### `ImportError: Flask is required for the Web API`
Flask is an optional extra starting in v1.5.0. Install with `pip install "rubberotter[web]"`.

### Web Serial Flasher fails to enter Caterina bootloader
Ensure you are using a **data-capable** USB cable (not charge-only) in Chrome or Edge, and close any open serial monitors (`platformio device monitor`, `screen`, `rubberotter`) before flashing.

### HM-10 BLE module does not respond to AT commands
Check that `TX1` (Pin 1) connects to HM-10 `RX` through the 1 kΩ / 2 kΩ divider, `RX1` (Pin 0) connects to HM-10 `TX`, and `BLE_UART_BAUD` matches your module (`9600` for stock HM-10, `115200` for ESP32 bridge).
