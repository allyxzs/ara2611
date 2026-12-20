# Contributing to ARA 2611 — Meteorologist · Rivers

Thank you for helping this local-first, trilingual (EN/PT/ES) earth and climate agent grow. Contributions that improve catchment-scale forecasting, flood and drought communication, and honest uncertainty are especially welcome.

## Ground rules
- **Local-first:** the page must keep working by opening `index.html` directly, with no server, account, tracker or network dependency for core features. Store user data only in the browser.
- **i18n parity:** every user-facing string must exist in English, Portuguese and Spanish with the same meaning. Update all three languages in the same change, and keep `README.md`, `README.pt-BR.md` and `README.es.md` in step.
- **Official warnings first:** never contradict or soften an official meteorological, hydrological or civil-defence warning. Present scenarios and triggers, not certainties.
- **Small, focused changes:** one topic per commit or pull request, with a clear message.

## Before you submit
1. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   All checks must pass. The suite verifies repository structure and trilingual parity; extend it when you add files or language strings.
2. Open `index.html` and try the feature in EN, PT and ES.
3. Update `CHANGELOG.md` and, when behaviour changes, `docs/guide.md` and `examples/scenarios.md` in all three languages.

## Style
- Plain HTML, CSS and JavaScript; no build step.
- Accessible markup: labels, contrast and keyboard-friendly controls.
- Specific, real content: name the catchment, rain type, antecedent condition, gauge trigger and decision you describe.

## Reporting problems
Open an issue with language, browser, steps to reproduce and expected behaviour. For forecast or warning content, cite the official source we should follow.
