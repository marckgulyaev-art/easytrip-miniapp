# Stage 5 — Aviasales Data API

- Existing flight form now calls the EasyTrip backend for cached Aviasales prices.
- Results show route, dates, price, transfers and approximate duration where supplied.
- Empty results and API errors show a fallback to the Aviasales search page.
- Travelpayouts credentials are not placed in the Mini App.

The live Telegram/Render flow still needs deployment and end-to-end testing.
- Recommendation-card flight actions now open the in-app search form first instead of immediately navigating to Aviasales.
- Cached result cards show the airline code when supplied by the Data API.


## Yandex Travel hotel search + package flow

- Replaced Ostrovok hotel navigation with Yandex Travel partner API search.
- Added region suggestion and hotel search requests through the EasyTrip backend.
- Hotel cards display provider images, rating, review count, available offer price, meal and cancellation information when supplied.
- A selected cached Aviasales fare can now be paired with hotel results; EasyTrip shows an estimated combined total and separate provider handoff links.
- Yandex OAuth token and affiliate clid are backend-only Render environment variables.
- Live hotel search requires Yandex Travel partner API access and credentials; without them the UI displays a configuration message instead of fabricated results.
