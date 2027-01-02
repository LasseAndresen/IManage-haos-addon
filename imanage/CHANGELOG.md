# Changelog

## 0.6.0
- **Wave 3 Complete (`Specs 012, 013, 014, 016 Phase A, 017, 018, 019, 020, 022, 023`)**:
  - **Toggleable Custody Mode, Family Household Profile & Tier A Multi-Calendar Google Sync (`Spec 020`)**: Composable `Adults` / `Children` / `defaultFamilyServings` profile and canonical `Shared Custody Schedule` toggle hiding all custody-only chrome, `amountSolo` fields, and Kiosk moons when off (plus non-destructive zero-child gating); multi-calendar Google Sync supporting 1 write-target calendar + multiple read calendars with read-only partner enforcement.
  - **Quick Capture & Life-Planner Sync Bridge (`Spec 019`)**: Topbar `+` slide-up sheet auto-routing Shop (default), Calendar, and Life-Plan intents with 1-tap override & Undo, offline-safe outbox + optional REST/webhook Life-Planner bridge, Solo-Day-only Focus card on Today & read-only Solo `/kiosk`, and 7 streamlined Settings accordions.
  - **Weekly Planning Simplification, Unified Leftovers Pool & Improvise Slot (`Specs 012, 022, 023`)**: Dedicated `leftover_items` pool (planned 2x + occurring in-kitchen, Fridge/Frozen w/ 1-tap Freeze +60d), single `Cook 2x` toggle, streamlined expandable Plan cards, shared `SwapMealSheet` (Today + Plan), and recipe-free `✨ Improvise` dinner nights.
  - **4-Year-Old Kiosk Dinner Vote & Kid-Weekend Activity Digest (`Specs 013, 014`)**: Parent-curated pictorial dinner duels on `/kiosk` over SSE with 2-step confirmation & Plan/Shop lock; Wed/Thu Kid-Weekend Activity Digest with Gemini Search Grounding, weather-matched evergreen fallback, and 1-tap Calendar sync.
  - **Work Hours, Flex Balance, BitaBIZ ICS & Smart Pickup Commute (`Specs 017, 018`)**: Parent-only `Calendar | Work Hours` sub-tab consuming HA `office_presence` + BitaBIZ ICS absences; Kid Office Workday pickup planner powered by Rejseplanen API 2.0 → Google Routes API v2 fallback (`rejseplanen_api_key`, `google_routes_api_key`), live address autocomplete, and Leave-in-15m / delay-shift pushes.
  - **Remote MCP Server — Phase A (`Spec 016`)**: Opt-in Streamable HTTP `/mcp` server with isolated revocable `mcpBearerToken`, 60 req/min rate limit, 9 Zod-validated tools (including `capture_quick_item`), and Settings audit log.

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
