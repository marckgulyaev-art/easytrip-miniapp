# Gamification v3

- Profile now displays Travel Coins, daily quest progress and weekly quest progress.
- Quest lists show live progress and their XP / Coins rewards.
- App actions send allow-listed events to the backend; XP and Coins are applied from server responses.
- Removed client-side XP increments from the event tracker to prevent localStorage-based XP farming.
- Purchases do not award points until a trusted partner confirmation integration exists.
