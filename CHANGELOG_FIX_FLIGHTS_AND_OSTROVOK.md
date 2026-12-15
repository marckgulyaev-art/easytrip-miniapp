# Flight results and Ostrovok deep links

- Flight search requests up to 30 cached Aviasales results instead of 10.
- Display all unique returned offers, with cheapest/fastest/optimal labels and additional unique alternatives; never duplicate offers to fill categories.
- Tightened passenger selector layout and shortened child/infant labels for narrow mobile screens.
- Added city-specific Ostrovok search URLs with selected check-in/check-out dates and guest count.
- Added Backend endpoint that converts the city-specific Ostrovok URL into a Travelpayouts partner deep link when token, marker, TRS and Ostrovok program access are configured.
- If deep-link conversion is unavailable, the endpoint marks the URL as non-affiliate rather than fabricating a partner link.

- Replaced the generic “Другой вариант” flight-card title with “Найденный рейс N”.
