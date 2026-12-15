# Mini App fix — edit answers and flight fallback

- The “Изменить ответы” action on recommendation results now opens the existing parameter summary instead of restarting the questionnaire at the first step.
- The summary keeps the existing per-field edit flow; saving a changed field returns to the summary.
- Flight-search network failures now show a clear fallback explanation and a direct Aviasales deep link carrying the selected route, dates, and passenger count.
- No cached or invented flight prices are shown when the backend request fails.

Backend was not changed.
