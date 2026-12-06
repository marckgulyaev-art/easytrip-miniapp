# Destination guide modal fix

- The guide modal is centered and constrained to the Telegram WebApp viewport.
- The guide content scrolls within the available height; flight/hotel actions remain sticky at the bottom of the guide.
- Closing the questionnaire now also closes the guide, preventing it from remaining visible over the home screen.
- No backend changes.

Replace only `easytrip-miniapp/index.html`.
