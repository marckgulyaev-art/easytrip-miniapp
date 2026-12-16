# Tutu flight search links

- Replaced the generic Tutu landing-page handoff with a route-specific flight-search URL.
- The URL carries origin/destination, outbound/return dates, economy class, and total traveler count using Tutu's confirmed route URL format.
- Applied the existing Travelpayouts deeplink endpoint to the generated destination URL so partner attribution is retained when the API conversion succeeds.
- Kept two actions inside each flight result card: the Aviasales ticket/search action and the Tutu search action. Removed the extra standalone Aviasales group-search button.
- Tutu numeric city IDs are currently configured only for the confirmed Moscow (491) ↔ Baku (136) pair. Other city pairs fail clearly instead of generating guessed or incorrect URLs.


## Follow-up: provider search buttons per flight card
- Added a separate group search button for Aviasales directly inside each flight card, labeled “Поиск Aviasales”.
- Kept the selected single-ticket action and Tutu search in the same card.
- Both provider searches now use the actual submitted origin/destination and requested departure/return dates, not the cached offer city/date fields.
- Tutu search continues to use only confirmed Tutu city IDs; currently confirmed mapping is Moscow (491) and Baku (136).
