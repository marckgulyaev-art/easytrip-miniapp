# Aviasales alignment update
- Show outbound and return dates/times separately.
- Display readable airline names for common airline IATA codes and flight numbers when supplied by the API.
- Show outbound/return duration and transfer information separately when supplied.
- Use the Aviasales-provided cached-offer URL for the selected result; if absent, use a route/date/passenger-specific search URL.
- Clarify when the click opens a route search fallback instead of a specific cached offer.

## Direct Aviasales handoff
- Removed the redundant intermediate flight confirmation screen.
- Selecting a flight now opens its Aviasales offer URL directly when available; otherwise opens a search with the same route, dates and passenger count.
