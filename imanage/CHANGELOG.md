# Changelog

## 0.5.0
- **Wave 2 Complete (`Specs 021, 010, 011, 015`)**:
  - **Modular Feature Toggles (`Spec 021`)**: Binary `On / Off` in-place switches inside Settings accordions (+ `🧩 More Features` catch-all) with non-destructive parent→child cascading, dynamic navigation/flow simplification, and Kiosk/cron/Bell gating.
  - **Handover Bag Checklist & Danish Weather-Wardrobe (`Spec 010`)**: Cycle-resetting `🌙 Pack Tonight` / `☀️ Morning Door-Grab` Slide-Up Bag Sheet with editable defaults & auto-clear at 100%, plus deterministic 4-tier Danish outerwear cues on Today and Kiosk morning Story-Path.
  - **Household Autopilot Scheduler & Quiet Hours (`Spec 011`)**: Built-in 1-minute idempotent cron firing Kid (`18:00`) / Solo (`19:00`) Dinner Start Push with Cooking Guide deep-links, Live Start-Dinner Preview, Quiet Hours (`21:30–07:00`), and zero-truncation `Off | Bell Only | Lock-Screen Push` routing.
  - **Home Assistant Bridge (`Spec 015`)**: Dedicated revocable `haBridgeToken`, flat `GET /api/ha/state` REST sensor feed, signed `POST /api/ha/events` webhooks (`washer_done` w/ 15-min dedup, Quiet Hours & 1-tap `✓ Laundry Moved` Bell clear, `rain_detected`, `office_presence`), 1-tap `📋 Copy HA YAML Blueprint`, and optional Nest Hub casting (`ha_base_url`, `ha_long_lived_token`, `ha_cast_entity_id`).

## 0.4.0
- Initial Home Assistant OS Add-on release (`ADR-0007`).
- Multi-arch `linux/arm64` + `linux/amd64` GHCR image persisting SQLite WAL at `/data/imanage.db`.
- Production API hardening: `Secure` HTTPS cookies, login brute-force rate limiting (`429`), fail-fast `SESSION_SECRET` / `PARENT_PASSCODE` guard, Google OAuth `state` CSRF verification, HTTP security headers, payload size limits (`413`), `/api/health/ready`, token-redacted structured logging, and Android PWA icons (`192x192` / `512x512`).
