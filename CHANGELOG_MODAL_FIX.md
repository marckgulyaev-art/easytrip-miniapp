# Fix: destination guide overlay

- Destination guide modal now uses a top-level stacking layer above the questionnaire.
- The modal is re-parented to `document.body` when opened, avoiding clipping/stacking issues from ancestor containers.
- Increased guide sheet height for better use on mobile.

Replace only `easytrip-miniapp/index.html` in the frontend repository. No backend changes.
