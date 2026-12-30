# Changelog

## 0.4.0
- Initial Home Assistant OS Add-on release (`ADR-0007`).
- Multi-arch `linux/arm64` + `linux/amd64` GHCR image persisting SQLite WAL at `/data/imanage.db`.
- Production API hardening: `Secure` HTTPS cookies, login brute-force rate limiting (`429`), fail-fast `SESSION_SECRET` / `PARENT_PASSCODE` guard, Google OAuth `state` CSRF verification, HTTP security headers, payload size limits (`413`), `/api/health/ready`, token-redacted structured logging, and Android PWA icons (`192x192` / `512x512`).
