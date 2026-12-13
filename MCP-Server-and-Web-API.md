# MCP Server & Hardened Web API

## Model Context Protocol (MCP) Server

Start via `rubberotter mcp` (or `rubberotter mcp --simulate` without hardware). Generate client configs with `rubberotter mcp --config-claude` or `--config-cursor`.

- **Default Approval Policy (`confirm`):** Read-only tools (`rubberotter_status`) run immediately; all HID tools require explicit approval (`approval_callback` or `approved: true`) unless `RUBBEROTTER_MCP_APPROVAL_MODE=allow_all` is set.
- **Kill-Switch:** Calling `rubberotter_estop` blocks all subsequent HID tool calls (`ERR_ESTOP_ACTIVE`) and sends `estop` to connected hardware.
- **Privacy-Safe Audit Logging:** Set `RUBBEROTTER_AUDIT_LOG=/path/to/audit.jsonl`. Raw `text`, `command`, `payload`, `body`, `key`, and `keys` values are **never** logged — only argument keys and scalar lengths.

## Hardened Flask Web API (`rubberotter[web]`)

- **No global mutable state:** Thread-safe `DeviceSessionManager` per Flask app instance.
- **Default-deny auth:** Every `/api/*` endpoint requires `Authorization: Bearer <token>` or `X-API-Key: <token>` (`RUBBEROTTER_API_TOKEN`) → `401 ERR_UNAUTHORIZED`.
- **Explicit confirmation:** Mutating HID routes require `X-Confirm-Action: true` (or JSON `"confirm": true`) → `403 ERR_CONFIRMATION_REQUIRED`.
- **Health endpoint:** `GET /api/health` returns SDK version, connection state, safety state, command counters, and ACK latency telemetry (`avg`, `p95`, `max`).
