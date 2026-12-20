# Contributing to ARA 2714 — Habitat Guardian · Insects

Thank you for helping improve this local-first, trilingual (EN/PT/ES) habitat-guardian agent for insects.

## Ground rules
- **Local-first**: no accounts, servers, trackers or network calls. The agent must work fully offline from `index.html` on site, and monitoring data must never leave the device.
- **Trilingual parity (i18n)**: every user-facing string, README section, guide paragraph and scenario must exist in English, Portuguese (pt-BR) and Spanish (es) with equivalent meaning.
- **Habitat ethics**: small reversible interventions, work only with permission, and never publish precise locations of rare species.

## Development
1. Clone the repository and open `index.html` — there is no build step.
2. Make your change, keeping the three languages in sync.
3. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass; CI runs the same command on every push and pull request.
4. Keep commits small and focused with clear imperative messages.

## Pull requests and issues
- Describe what changed and why, in any of the three languages, and confirm `node tests/run.mjs` passes.
- Documentation changes must update `docs/guide.md` and `examples/scenarios.md` in all three languages.
- Issue reports should include browser, language and steps to reproduce — never precise sensitive locations.
