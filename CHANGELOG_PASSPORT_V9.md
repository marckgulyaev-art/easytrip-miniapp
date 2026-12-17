# EasyTrip Passport v9 — country click and booking flow

- Replaced the country-list row action with a distinct, visible button target so opening a country/plan is easier on mobile.
- Country wishlist entries now open a country card with a clear "Plan trip" action.
- Added default destination-city suggestions for common countries (editable by the user).
- Saving a trip now opens its trip detail card immediately, with Aviasales flight search and Ostrovok hotel search actions.
- Planned countries imported from the Passport API/local planned list are linked into the local trip list so their plan, booking actions and visit-confirmation flow can be opened.
- Added visit-confirmation action to the trip detail view.
- Flight and hotel search carry trip dates and traveler count into their existing search forms.

Backend unchanged. Partner purchases are not automatically confirmed; provider search opens via the existing Aviasales/Ostrovok flows.
