# Protocol v1 Reference

## Binary Command Frame

```text
STX (0x02) | VER (0x01) | SEQ (1B) | LEN_HI (1B) | LEN_LO (1B) | PAYLOAD (<=384 B) | XOR(PAYLOAD) | ETX (0x03)
```

- **Length:** 16-bit **big-endian** (`LEN_HI`, `LEN_LO`), maximum `384` bytes.
- **Checksum:** Cumulative XOR over **payload bytes only**.

## 6-Byte ACK Frame

```text
STX (0x02) | VER (0x01) | SEQ (1B) | STATUS (1=OK, 0=ERR) | CODE (1B) | ETX (0x03)
```

| Code | Meaning |
| :---: | :--- |
| `0` | Success |
| `1` | Unknown/empty command, bad version, or invalid arguments |
| `2` | Payload exceeds `384` bytes |
| `3` | XOR checksum mismatch |
| `4` | `ERR_SAFETY_BLOCKED` — Device is in `PASSIVE` or `ESTOPPED` state |

## Key Framed Commands

| Command | Description |
| :--- | :--- |
| `safety status` / `safety arm` / `safety disarm` | Inspect, arm, or disarm HID execution |
| `estop` / `safety reset` | Latch emergency stop or clear latch back to `PASSIVE` |
| `type "<text>"` | Type ASCII/keymap-translated text |
| `enter` / `tab` / `backspace` | Key taps |
| `press` / `hold` / `release <mod>` | Modifier key control |
| `mouse move <dx> <dy>` / `mouse click <btn>` / `mouse scroll <n>` | Mouse control |
| `jiggler on\|off\|toggle` | Background mouse jiggler |
| `vibrate <ms>` | Haptic motor pulse |
| `macro define m0 { ... }` / `macro run m0` | EEPROM macro slots (`m0`–`m5`, max 255 B) |

Single-byte quick actions (`0x11`–`0x85`) are also gated by `safety_is_armed()`.
