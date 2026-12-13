# Python SDK & CLI

## Optional Extras (`python/pyproject.toml`)

- `pip install rubberotter` — Core SDK & CLI (`pyserial`, `bleak`).
- `pip install "rubberotter[web]"` — Adds Flask for the local diagnostic Web API.
- `pip install "rubberotter[dev]"` — Full test, lint (`ruff`), and build tooling.

## Core Modules

- `rubberotter.client`: `RubberOtter`, `AsyncRubberOtter`, `BLERubberOtter`
- `rubberotter.simulator`: `VirtualRubberOtter` (zero OS HID injection)
- `rubberotter.diagnostics`: `DeviceHealthTracker`, `collect_health_report`
- `rubberotter.accessibility`: `AccessibilityProfile`, `BUILTIN_PROFILES` (`switch_access`, `low_motor_effort`, `screen_reader_assist`), `AssistiveWorkflowRunner`
- `rubberotter.protocol`: `build_frame`, `parse_ack`, `PAYLOAD_MAX`

Full auto-generated API reference: [`docs/api-reference.md`](https://github.com/AtaCanYmc/RubberOtter/blob/main/docs/api-reference.md).
