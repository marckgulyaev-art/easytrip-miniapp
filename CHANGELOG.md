# EasyTrip — Aviasales navigation fix

- Kept the existing in-app flight price search (`GET /api/flights/search`) and result cards unchanged.
- Removed the automatic `Telegram.WebApp.close()` call after opening an external provider link.
- Provider links still open through Telegram `openLink`; returning to Telegram should leave EasyTrip available with its current screen/state.
- Outside Telegram, the link opens in a separate tab where allowed, with same-tab fallback.

No backend, API credentials, profile, recommendations, favorites, trips, or Travel Passport code was changed.
