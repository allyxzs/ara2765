# Contributing to ARA 2765 · Tracker · Owls

Thank you for helping this local-first, trilingual (EN/PT/ES) owl Tracker grow. Contributions of every size are welcome: a corrected fact, a sharper species description, a translation fix, or a new tracking scenario.

## Ground rules
- **Local-first, always.** The agent must keep working from a single `index.html` with no account, no tracking and no network calls. User data stays in the browser (`localStorage`, `ara2765:` prefix) unless the user exports it.
- **Trilingual parity.** Every user-facing string exists in English, Portuguese (pt-BR) and Spanish. If you add or change a fact, quiz question, species card or interface label in one language, update the other two in the same change. The READMEs (`README.md`, `README.pt-BR.md`, `README.es.md`) and `docs/guide.md` follow the same rule.
- **Owl ethics.** Never add exact nest or roost locations, playback recommendations near nests, or advice that disturbs birds. Tracking means listening, reading signs and keeping distance.
- **Accuracy.** Facts and species notes should be checkable against a field guide. Say which source you used in your pull request description.

## Development workflow
1. Fork and clone the repository, or edit directly if you have access.
2. Open `index.html` in a browser and try your change in all three languages.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   The tests check that required files exist, that EN/PT/ES content stays in parity, and that the agent keeps its six facts, quiz questions and species entries. CI runs the same command on every push and pull request.
4. Keep commits small and descriptive, one logical change per commit.

## What to work on
- New tracking scenarios in `examples/scenarios.md` (English, with PT and ES summaries).
- Clearer wording in `docs/guide.md`, keeping the three language sections equivalent.
- Accessibility: keyboard navigation, contrast, and screen-reader labels in all three languages.
- Bug fixes in `index.html` that preserve the local-first design.

## Pull requests
Describe what changed, which languages you touched, and confirm that `node tests/run.mjs` passes. Screenshots in each language help reviewers a lot.

## Português (resumo)
Contribuições são bem-vindas mantendo três regras: local-first (sem conta, sem rede, dados no navegador), paridade trilíngue EN/PT/ES em todo texto visível e ética com as corujas (nunca publique locais exatos de ninho). Antes de enviar, rode `node tests/run.mjs` e confirme que os testes passam.

## Español (resumen)
Las contribuciones son bienvenidas manteniendo tres reglas: local-first (sin cuenta, sin red, datos en el navegador), paridad trilingüe EN/PT/ES en todo texto visible y ética con los búhos (nunca publiques lugares exactos de nido). Antes de enviar, ejecuta `node tests/run.mjs` y confirma que las pruebas pasan.
