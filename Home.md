# RubberOtter Wiki

Welcome to the official engineering wiki for **RubberOtter** — an open-source **ATmega32U4 + HM-10/ESP32** wireless USB Human Interface Device (HID) hardware platform, browser Caterina 1200 bps Web Serial flasher, and Python SDK/CLI/MCP server.

## Platform Overview

| Layer | Location | Summary |
| :--- | :--- | :--- |
| **ATmega32U4 Firmware** | `firmware/src/` | Modular C++11 firmware with USB HID keyboard/mouse, `Safety` state machine (Pin 3 Confirm / Pin 4 E-Stop), EEPROM macros (`m0`–`m5`), and non-US keymaps |
| **Web Serial Flasher** | `site/` | Zero-build browser AVR109 Intel HEX flasher with one-click GitHub Releases fetching and live payload simulator |
| **Python SDK, CLI & MCP** | `python/` | Sync/async BLE & Serial client, `VirtualRubberOtter` simulator, `DeviceHealthTracker`, accessibility profiles, hardened Flask Web API, and stdio MCP server |
| **Open Hardware** | `hardware/` | Rev 1.2 parametric OpenSCAD enclosure, STL exports, KiCad 8 schematic, and versioned BOM CSV |

## Ecosystem Positioning

| Project | Role |
| :--- | :--- |
| **[RubberOtter](https://github.com/AtaCanYmc/RubberOtter)** | Low-cost, education-focused classic ATmega32U4 hardware platform |
| **[RubberOrca](https://github.com/AtaCanYmc/RubberOrca)** | Next-generation single-chip ESP32-S3 hardware platform |
| **[RubberDeck](https://github.com/AtaCanYmc/RubberDeck)** | Shared desktop, mobile, and PWA control UI |

## Where to Start

- New to RubberOtter? Start with **[Quick Start](Quick-Start)**.
- Building the hardware? Follow **[Hardware Build & Wiring](Hardware-Build-and-Wiring)** (check the mandatory 1 kΩ / 2 kΩ HM-10 voltage divider).
- Integrating with AI agents or scripts? See **[Python SDK & CLI](Python-SDK-and-CLI)** and **[MCP Server & Web API](MCP-Server-and-Web-API)**.
- Have a question? Open a thread in **[GitHub Discussions](https://github.com/AtaCanYmc/RubberOtter/discussions)**.
