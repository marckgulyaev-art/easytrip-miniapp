# Wizard close button fix

- The first-step "Закрыть" button now invokes `closeWizard()` directly instead of relying on the current wizard step index.
- `wizardBack()` now closes the wizard immediately when the current step is zero or lower, and persists the decremented step when navigating backward.
- Editing an answer still returns to the parameter summary.

This fixes stale wizard-step state causing the close action on the departure-city screen to navigate to the pet question.
