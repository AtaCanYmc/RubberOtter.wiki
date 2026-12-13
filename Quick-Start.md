# Quick Start

## 1. Flash Firmware in the Browser (No CLI Required)

1. Open the [RubberOtter Web Serial Flasher](https://atacanymc.github.io/RubberOtter/) in Chrome or Edge.
2. Select your board (`Pro Micro` or `Leonardo`).
3. Click **Fetch Latest Release** or load a verified `.hex` file, then flash via 1200 bps Caterina AVR109.

## 2. Build & Flash via PlatformIO

```bash
cd firmware
platformio run -e pro_micro_hid
platformio run -e pro_micro_hid --target upload
platformio test -e native
```

Available CI environments: `leonardo`, `leonardo_hid`, `pro_micro`, `pro_micro_hid`, `pro_micro_hid_esp32`, `pro_micro_hid_trq`.

## 3. Install Python SDK & CLI

```bash
# Core SDK + CLI (USB Serial + BLE, no Flask required)
pip install rubberotter

# Optional local diagnostic Web API
pip install "rubberotter[web]"

# Homebrew (macOS / Linux)
brew install AtaCanYmc/tap/rubberotter
```

## 4. Test Without Physical Hardware

```bash
rubberotter doctor --simulate --ping
rubberotter mcp --list-tools
```

```python
from rubberotter import VirtualRubberOtter

with VirtualRubberOtter(safe_mode_default=True) as sim:
    sim.safety_arm()
    sim.type("Hello RubberOtter")
    print(sim.event_log)
```
