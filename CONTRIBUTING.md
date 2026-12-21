# Contributing to ARA 2942 — Home Chronicler · Shopping

Thanks for improving ARA 2942, a local-first, trilingual (EN/PT/ES) Home Chronicler agent for Shopping. Welcome: price-history views, warranty/expiry tracking, chronicle exports, translation fixes, new scenarios in `examples/scenarios.md`.

## Principles
- **Local-first:** no accounts, servers, analytics or network calls. Purchase history, prices and household notes stay in the browser.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Change one, update all three; keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync.
- **Single-file app:** the agent lives in `index.html`, dependency-free, offline after first load.
- **Trustworthy records:** dates, prices and warranties must be exact and exportable; never silently alter history.

## Development
1. Open `index.html` or serve the folder statically.
2. Edit `index.html`, `docs/guide.md` or `examples/scenarios.md`.
3. Run tests before committing:

```bash
node tests/run.mjs
```

CI runs the same command on push and pull request.

## Pull requests
- One topic per PR; explain the chronicling benefit in any of the three languages.
- Confirm `node tests/run.mjs` passes; note manual checks (browser, language, export).
- Update `CHANGELOG.md` under "Unreleased" for behaviour changes.

## Translations
Use everyday vocabulary — receipt/cupom/recibo, warranty/garantia/garantía, price/preço/precio — with locale-aware dates and currency formatting.
