# Contributing to ARA 2785 — Tracker · Bats

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for tracking bats. Contributions of all sizes are welcome: bat facts, translations, accessibility fixes, field-workflow ideas and tests.

## Ground rules
- **Local-first, always.** No accounts, no analytics, no network calls, no tracking. User data stays in the browser (`localStorage` under the `ara2785:` namespace). Any feature that needs a server needs discussion first.
- **i18n parity.** Every user-facing string must exist in English, Português (pt-BR) and Español. If you add a bat fact, quiz question, label or guide section in one language, add the equivalent in the other two in the same change. Keep the three READMEs (`README.md`, `README.pt-BR.md`, `README.es.md`) and `docs/guide.md` in sync.
- **Wildlife ethics.** Content must never encourage handling bats, entering closed roosts, or publishing exact locations of sensitive colonies. Prefer generalised locations and honest confidence levels (confirmed / probable / possible).
- **Honest limits.** This is a local learning and field-notes tool, not a field guide or veterinary advice. Keep that framing in new content.

## Development
1. Open `index.html` in a browser — there is no build step.
2. Make your change, keeping the page self-contained.
3. Run the tests before committing:

```sh
node tests/run.mjs
```

All tests must pass. If you add a feature, extend `tests/run.mjs` so the new behaviour (and its EN/PT/ES strings) is covered.

## Commits and pull requests
- Use small, focused commits with clear messages (for example `Add emergence-count hint in EN/PT/ES`).
- Describe what changed, why, and how you tested it (`node tests/run.mjs` output).
- Screenshots help for interface changes; never include real roost coordinates or personal data in them.

## Translations
Native-speaker review is especially valued. For bat terminology, prefer the terms local bat groups actually use (for example *abrigo* / *refugio* for roost, *emergência* / *emergencia* for emergence) and keep species names in italics with common names in each language.

## Reporting problems
Open an issue with your browser, language setting, steps to reproduce, and whether local data was involved. Do not paste private field notes or exact sensitive locations into issues.
