# Safety State Machine & Emergency Stop

RubberOtter boots in a safe passive state by default (`SAFE_MODE_DEFAULT=1`) so unconfirmed or stray BLE/Serial traffic cannot inject HID keystrokes.

```mermaid
stateDiagram-v2
    [*] --> PASSIVE: Boot (SAFE_MODE_DEFAULT=1)
    PASSIVE --> ARMED: Pin 3 Confirm / safety arm
    ARMED --> PASSIVE: safety disarm / USB disconnect
    PASSIVE --> ESTOPPED: Pin 4 E-Stop / estop
    ARMED --> ESTOPPED: Pin 4 E-Stop / estop (releases all HID)
    ESTOPPED --> PASSIVE: safety reset / Pin 3 (after Pin 4 released)
```

## Key Guarantees

- **Blocked in `PASSIVE` and `ESTOPPED`:** All HID commands and single-byte shortcuts (`0x11`–`0x85`) return `ACK code 4` (`ERR_SAFETY_BLOCKED`).
- **Immediate E-Stop:** Pressing **Pin 4** or sending `estop` immediately calls `Keyboard.releaseAll()`, releases all mouse buttons, stops the jiggler, and latches `SAFETY_ESTOPPED`.
- **Disconnect Fail-Safe:** Dropping USB Serial while `ARMED` automatically returns the device to `SAFETY_PASSIVE` and releases all HID keys.
- **Headless Override:** Legacy setups without a Pin 3 button can either send `safety arm` over trusted USB Serial or compile with `-D SAFE_MODE_DEFAULT=0`.
