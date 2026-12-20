# Gamification navigation fix

- Removed the legacy weekly mission card from the home screen; it duplicated the new quest system.
- Added a dedicated `Задания` screen containing the complete daily and weekly quest lists.
- Added a persistent `Задания` item to the bottom navigation.
- Added a clear home-screen entry point and a profile shortcut to the unified quest screen.
- Kept profile XP, country/trip stats, Travel Coins balance, and daily/weekly completion counters.
- Removed the obsolete client-side mission progress display from the home screen.

The quest progress and reward calculations remain server-authoritative in the existing gamification API.
