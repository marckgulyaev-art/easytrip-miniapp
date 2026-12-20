# Passport map tab fix v1.6

- Added direct click handlers to all passport tabs as a fallback.
- Added a delegated click handler on the passport tabs container.
- The Map tab explicitly calls `renderPassport('map')`, which renders the interactive world map and applies trip statuses.
- Kept the existing passport data and map rendering logic unchanged.

Commit: `fix(miniapp): make passport map tab navigation reliable`
