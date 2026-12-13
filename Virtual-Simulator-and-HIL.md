# Virtual Simulator & HIL Testing

## Isolated Virtual Device Simulator

`VirtualRubberOtter` implements the full v1 binary frame parser, `SafetyState`, EEPROM macros (`m0`–`m5`), and jiggler in memory with **zero OS HID injection**.

## Automated HIL Smoke Harness (`scripts/hil_smoke.py`)

```bash
# Simulator dry-run (runs in CI on every push)
make test-hil

# Physical ATmega32U4 bench verification
python3 scripts/hil_smoke.py --port /dev/ttyACM0 --json-report hil-hw-report.json
```

Verifies: `connect`, `safety_status`, `passive_blocks_hid` (`code=4`), `arm_vibrate_disarm`, and `estop_and_reset`. See [`docs/hil-testing.md`](https://github.com/AtaCanYmc/RubberOtter/blob/main/docs/hil-testing.md).
