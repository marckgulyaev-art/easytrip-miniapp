# Remove Tutu flight search

- Removed Tutu search buttons from flight result cards.
- Removed the Tutu affiliate URL and route/deeplink builder from the Mini App.
- Kept the Aviasales selected-ticket action and the Aviasales group search action for multi-passenger searches.
- Tutu can be reconsidered after a supported, reliable parameterized search integration is available.


Correction: remove only Tutu. Keep the per-flight group search button "Поиск Aviasales" for trips with more than one passenger. The Mini App renders this button as `.flight-group-search-btn` and routes it through `openProviderFlightSearch()` with the selected origin, destination, departure/return dates, and passenger counts.
