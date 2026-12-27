---
name: device-api-contract
description: Use when changing the ESP32-to-backend Device API, device authentication, event batches, offline synchronization, card validation, GPS telemetry, or firmware compatibility.
---

# Device API Contract

1. Read the current OpenAPI contract and firmware-facing examples before changing request/response schemas.
2. Use versioned routes, initially `POST /api/v1/device/events`. A breaking contract change requires a new version and a documented migration window.
3. Treat each device as untrusted. Authenticate it with a unique per-device key and validate HMAC-SHA256 over the raw request body before processing.
4. Every event must have a stable device-generated `event_id`; enforce unique `(device_id, event_id)` in the database.
5. Track monotonic `seq` values, detect missing ranges and replay, and reconcile gaps explicitly. Do not silently drop events.
6. Store both device event timestamp and server `received_at`; device time is not authoritative.
7. Define independent per-event outcomes in batch responses; one invalid event must not hide results for other events.
8. Device retries must be safe and idempotent. Verify that duplicate delivery cannot open/close a trip twice or debit a wallet twice.
9. Keep the server authoritative for balance, final fare, card status, and fare-policy version.
10. Stage 2 security includes versioned denylist synchronization and secure-card SUN/CMAC validation (e.g. NTAG 424 DNA with PN532); never claim UID-only anti-cloning protection.
11. Offline acceptance must be bounded by explicit risk rules (fare cap, limited negative balance, current denylist version, durable queue, and later reconciliation).
12. Document every schema change, add contract tests, and coordinate a real device/simulator test before freezing a contract version.
