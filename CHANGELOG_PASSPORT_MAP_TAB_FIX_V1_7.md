# Passport map tab persistence fix v1.7

- Root cause: the shared `update()` routine always called `renderPassport('stamps')`, resetting the selected passport tab after unrelated profile/XP refreshes.
- Added `passportActiveTab` state and made `renderPassport()` the single place that updates it.
- Profile refreshes and passport data refreshes now re-render the selected tab instead of forcing Stamps.
- Re-entering Passport from another main section still opens the default Stamps tab; navigating within Passport preserves the selected tab.
