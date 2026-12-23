# EasyTrip Mini App v2.7.8 — trip lifecycle consistency

- Server passport trips are merged into `easytripChosenTrips` by `passportTripId`, with a cautious unique match for legacy local trips.
- Only `status === verified` is displayed as a confirmed visit; `trip_type === history` alone no longer grants confirmed status.
- Planned, pending review, unverified historical and verified trips are shown in separate groups.
- Successful evidence submission immediately changes the local trip state to `pending`.
- Destinations added from saved collections are now also created in the server passport when opened inside Telegram; local-only fallback remains available and is disclosed to the user.

Backend API contract is unchanged.
