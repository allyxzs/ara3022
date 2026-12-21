# Contributing to ARA 3022 · Imaginary Cartographer

Thanks for helping the Cartographer chart new realms. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent: a single `index.html`, no build step, no account, no server.

## Ground rules
- **Local-first:** never add trackers, analytics, remote fonts or network calls that send atlases anywhere. Maps belong on the user's device; export is always user-initiated.
- **i18n parity:** every user-visible string must exist in English, Português (PT-BR) and Español, with the same keys and meaning. Update `README.md`, `README.pt-BR.md` and `README.es.md` together when behaviour changes.
- **No build step:** keep the page runnable by simply opening `index.html`. Plain HTML/CSS/JS only.

## Before you commit
1. Run the test suite: `node tests/run.mjs` (Node 20, same as CI). It checks page structure, language parity and required files such as `docs/banner.svg`.
2. Open `index.html` locally and try all three languages; check the mapping flow end to end (realm seed, anchors, routes, save, reload, export).
3. Keep commits small and specific — one idea per commit, with a clear message (for example `Add PT-BR legend labels for sky ports`).

## Pull requests
Describe what changed, which languages you touched, and how you tested. Screenshots in EN/PT/ES are welcome for UI changes. CI (`.github/workflows/ci.yml`) runs `node tests/run.mjs` on every push and pull request; GitHub Pages deploys `main` via `.github/workflows/pages.yml`.

## Português (resumo)
Mantenha o projeto local-first (sem rastreadores nem envio de dados), paridade trilíngue EN/PT/ES em toda string visível e rode `node tests/run.mjs` antes de enviar. Commits pequenos e específicos, um por ideia.

## Español (resumen)
Mantén el proyecto local-first (sin rastreadores ni envío de datos), paridad trilingüe EN/PT/ES en cada texto visible y ejecuta `node tests/run.mjs` antes de enviar. Commits pequeños y específicos, uno por idea.
