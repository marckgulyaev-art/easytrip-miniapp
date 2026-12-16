# Partner providers update — 2026-12-16

## Mini App
- Added a dedicated Package Tours entry point on the home screen.
- Added Level.Travel and Travelata partner-link actions in the Package Tours screen.
- Added Tutu.ru as an additional flight-search partner action while preserving the existing Aviasales API flow.
- Added Yandex Travel as an additional hotel-search partner action and retained Ostrovok as the primary hotel partner.
- Added the partner URLs supplied by the project owner, including their erid parameters.

## Important
- These are affiliate redirects, not live API integrations.
- Partner search parameters (cities, dates, passenger/guest counts) are not guaranteed to carry over; users may need to enter them on the provider website.
- No backend changes were required. Aviasales API integration and existing group-ticket logic remain unchanged.
