# Tutu flight search links

- Replaced the generic Tutu landing-page handoff with a route-specific flight-search URL.
- The URL carries origin/destination, outbound/return dates, economy class, and total traveler count using Tutu's confirmed route URL format.
- Applied the existing Travelpayouts deeplink endpoint to the generated destination URL so partner attribution is retained when the API conversion succeeds.
- Kept two actions inside each flight result card: the Aviasales ticket/search action and the Tutu search action. Removed the extra standalone Aviasales group-search button.
- Tutu numeric city IDs are currently configured only for the confirmed Moscow (491) ↔ Baku (136) pair. Other city pairs fail clearly instead of generating guessed or incorrect URLs.
