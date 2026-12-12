# Stage 5 — Aviasales Data API

- Existing flight form now calls the EasyTrip backend for cached Aviasales prices.
- Results show route, dates, price, transfers and approximate duration where supplied.
- Empty results and API errors show a fallback to the Aviasales search page.
- Travelpayouts credentials are not placed in the Mini App.

The live Telegram/Render flow still needs deployment and end-to-end testing.
- Recommendation-card flight actions now open the in-app search form first instead of immediately navigating to Aviasales.
- Cached result cards show the airline code when supplied by the Data API.
