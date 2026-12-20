# EasyTrip — date wheel overlay and past-date restrictions

- Raised the wheel picker overlay above existing Mini App modals using a maximum practical stacking level and isolated stacking context.
- Append the picker overlay to the document root body and lock background scrolling while it is open.
- Enforce today's date as the minimum selectable date for every native date field, while preserving any later field-specific minimum (for example, return date after departure or check-out after check-in).
- Clamp an already-stored date to the valid minimum/maximum when opening the picker, and keep existing ISO `YYYY-MM-DD` values and input/change events.
- Kept the MutationObserver so dynamically rendered date fields receive the same behavior.

Commit: `fix(miniapp): show date picker above modals and block past dates`
