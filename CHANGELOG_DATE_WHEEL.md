# EasyTrip — universal scroll-wheel date picker

- Added one reusable day/month/year scroll-wheel picker for every native `input[type="date"]` in the Mini App.
- Uses a MutationObserver so date fields rendered later in wizard steps, modals, trip editing, flight search, hotel search, and country trip planning receive the same control.
- Keeps the original date input in the DOM (visually hidden) so existing application code continues to read ISO `YYYY-MM-DD` values.
- Dispatches input/change events after confirmation to preserve existing state updates and validation.
- Respects native `min` and `max` attributes; keeps return/check-out dates from preceding departure/check-in in known paired forms.
- Does not change backend APIs, data formats, or booking integrations.

Commit: `feat(miniapp): add universal scroll-wheel date picker`
