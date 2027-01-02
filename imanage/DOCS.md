# IManage — Home Assistant OS Add-on

Custody-aware household co-pilot (English Android PWA) + Danish Kitchen Kiosk (`/kiosk`), persisting SQLite cleanly to `/data/imanage.db` so Home Assistant's built-in Google Drive Backups automatically protect all your recipes, custody rules, pantry, and preferences.

## Quick Setup

### 1. Required Security Options
Before starting the add-on with public HTTPS exposure (`require_auth_in_prod: true`), fill in:

- **`parent_passcode`**: A strong passcode to unlock the Parent PWA.
- **`session_secret`**: A random 32-byte hex secret (minimum 16 characters; cannot be left blank or a placeholder). Generate one from any terminal:
  ```bash
  openssl rand -hex 32
  ```
- **`cookie_secure`**: Keep `true` when accessed over HTTPS (Cloudflare Tunnel). Set `false` only if testing temporarily over plain LAN HTTP on an IP address.

### 2. Optional Integrations
- **Gemini Vision (`gemini_api_key`)**: Enables Danish receipt photo scanning, fridge scanning, and cookbook page OCR.
- **Salling Clearance (`salling_api_key`)**: Optional official Salling Food Waste API key (weekly Netto / Rema 1000 / Føtex tilbudsavis deals work without it).
- **Google Calendar Two-Way & Multi-Calendar Sync (`google_client_id`, `google_client_secret`, `google_redirect_uri`)**: Set `google_redirect_uri` to `https://imanage.<yourdomain>/api/auth/google/callback` and add the same URI in Google Cloud Console. *(Upgrading from `0.5.0`? Tap **Reconnect** once in **Settings → 📅 Calendars & Commute** to grant read access for Tier A multi-calendar family sync.)*
- **Smart Pickup Commute (`rejseplanen_api_key`, `google_routes_api_key`)**: Optional keys for live Danish transit/car pickup ETAs and live address autocomplete (falls back cleanly to static estimates and Photon/Nominatim without keys).
- **Android Web Push (`vapid_public_key`, `vapid_private_key`, `vapid_subject`)**: Generate a free VAPID keypair with `npx web-push generate-vapid-keys`.
- **Optional Outbound Home Assistant Cast (`ha_base_url`, `ha_long_lived_token`, `ha_cast_entity_id`)**: Only needed if you want the 1-tap *Cast Kiosk to Nest Hub* button in Settings. Standard two-way Home Assistant sensors & webhooks (`GET /api/ha/state`, `POST /api/ha/events`) work out of the box using the dedicated `HA Bridge Token` and `📋 Copy HA YAML Blueprint` inside **Settings → 🇩🇰 Kitchen Kiosk & Home Assistant**.
- **In-App Optional Integrations (No Add-on Env Required)**: Enable **Remote MCP Server (`/mcp`)** or configure the **Life-Planner Sync Bridge** directly inside **Settings → ✨ AI & Integrations**.

### 3. Connect Cloudflare Tunnel (`Cloudflared` Add-on)
1. Check the **Hostname** shown on this add-on's **Info** tab in Home Assistant (typically `<repo-hash>-imanage`).
2. In the Home Assistant **Cloudflared** add-on (or Cloudflare Zero Trust → Networks → Tunnels), add a Public Hostname:
   - **Hostname**: `imanage.<yourdomain>`
   - **Service**: `http://<addon-hostname>:3000`
3. Visit `https://imanage.<yourdomain>/api/health/ready` and confirm `{"status":"ready","db":"ok"}`.

### 4. Automated Google Drive Backups
IManage stores its SQLite WAL database at `/data/imanage.db` and executes `PRAGMA wal_checkpoint(TRUNCATE)` on clean shutdown (`SIGTERM`). Home Assistant's **Settings → System → Backups → Google Drive** automatically includes `/data` in every scheduled backup.

### 5. Danish Kitchen Tablet (`/kiosk`)
Open **Settings → Kiosk** in the Parent PWA to copy your revocable Kiosk URL, and append `&locked=1` on a child-accessible wall tablet:
```
https://imanage.<yourdomain>/kiosk?token=<kioskToken>&locked=1
```
