# Aviasales passenger groups

- Added separate adult, child (2–11), and infant (under 2) counts to the companion step and flight search form.
- Preserved the selected companion type while allowing mixed adult/child groups.
- For a single adult, the selected cached Aviasales offer URL is retained. For groups, the selected result opens an Aviasales route search URL with the documented adult/child/infant passenger suffix.
- Cached prices are shown as an adult-based estimate; child and infant fares are explicitly not represented as exact totals.

- Replaced the raw cached-flight list with up to three grounded recommendations: cheapest, fastest (when duration data exists), and optimal (price/time balance). Each recommendation keeps its own source offer data.
- Solo adult selection opens the selected cached Aviasales offer; any multi-passenger group opens a route search carrying adult/child/infant counts.

## Update — passenger selection, editing and Ostrovok (2026-12-15)
- Reset adult/child/infant counts to the selected companion preset when switching between One, Couple, Family and Friends; preserve explicit zero values.
- Editing an answer from recommendations now returns to the existing results without launching a new recommendation run. A separate “Обновить подбор” action appears after edits.
- Keep only distinct cached flight offers for cheapest/fastest/optimal recommendations. If the provider cache has fewer than three unique offers, explain that rather than duplicating a ticket.
- Removed Yandex Travel hotel search/API UI. Hotel search now hands off to the existing Ostrovok Travelpayouts affiliate link; city/dates/guest details must be entered on Ostrovok until API access is approved.
