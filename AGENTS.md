# Repository Guidelines

## Project Structure & Module Organization
- `module/` contains the FoundryVTT system logic (documents, data models, sheets, helpers, dice dialogs). Entry point is `module/magic-overflow.mjs`.
- `templates/` holds Handlebars UI templates for actors, items, and roll dialogs.
- `styles/` contains CSS, with component-level files in `styles/components/` and the main bundle in `styles/main.css`.
- `lang/en.json` provides localization strings.
- `pack/` stores compendium data (currently `pack/talents.json`).
- `system.json` is the FoundryVTT manifest and version source of truth.
- `docs/mo.pdf` contains the rules reference.
- `docs/implementation-checklist.md` tracks what is implemented vs. missing or needing changes.

## Build, Test, and Development Commands
This repo does not define build or test scripts (no `package.json`/`Makefile`). Development is typically done by linking the repository into a local FoundryVTT `Data/systems/` directory and reloading Foundry.
- Example: update `system.json`, then refresh the Foundry client to pick up changes.
- Runtime validation: open the browser console in Foundry to check for JS errors after edits.

## Coding Style & Naming Conventions
- Indentation: 4 spaces (see `module/magic-overflow.mjs`).
- Modules are ES modules with `.mjs` extensions.
- Use descriptive class names with `MagicOverflow` prefixes (e.g., `MagicOverflowActor`, `MagicOverflowSpellData`).
- Keep template names aligned with their sheet/dialog purpose (e.g., `templates/items/spell-sheet.hbs`).
- CSS is organized by component; prefer updating existing component files instead of adding new global rules.

## Testing Guidelines
No automated tests are present. Verify behavior in FoundryVTT.
- Load a world, open actor and item sheets, and exercise roll dialogs.
- Check that compendium entries (`pack/talents.json`) render correctly.

## Commit & Pull Request Guidelines
- Recent commit messages are short, imperative sentences (e.g., `Fix resilience field`). Keep that style.
- PRs should include a brief summary of changes.
- PRs should include relevant issue links when applicable.
- PRs should include screenshots or GIFs for UI changes (sheets, dialogs, or CSS updates).
- PRs should note manifest changes such as version bumps in `system.json`.

## Configuration & Compatibility
- Update `system.json` when changing system metadata or compatibility versions.
- Keep localization strings in `lang/en.json` rather than hardcoding UI text in templates or JS.
