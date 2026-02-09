# Magic Overflow System Implementation Checklist

## Architecture Overview (High Level)
- Entry point: `/Users/crownberry/Projects/magic-overflow/module/magic-overflow.mjs` registers data models, sheets, and Handlebars helpers.
- Config/localization: `/Users/crownberry/Projects/magic-overflow/module/helpers/config.mjs` + `/Users/crownberry/Projects/magic-overflow/lang/en.json` drive labels and UI text.
- Data models:
  - Actor: `/Users/crownberry/Projects/magic-overflow/module/data/actor-data.mjs`
  - Item (talent/spell): `/Users/crownberry/Projects/magic-overflow/module/data/talent-data.mjs`, `/Users/crownberry/Projects/magic-overflow/module/data/spell-data.mjs`
- Documents/sheets:
  - Actor sheet: `/Users/crownberry/Projects/magic-overflow/module/sheets/actor-sheet.mjs` with template `/Users/crownberry/Projects/magic-overflow/templates/actor-sheet.hbs`
  - Item sheets: `/Users/crownberry/Projects/magic-overflow/module/sheets/talent-sheet.mjs`, `/Users/crownberry/Projects/magic-overflow/module/sheets/spell-sheet.mjs`
- Dice/roll system:
  - Base dialog: `/Users/crownberry/Projects/magic-overflow/module/dice/base-roll-dialog.mjs`
  - Risk: `/Users/crownberry/Projects/magic-overflow/module/dice/risk-roll-dialog.mjs`
  - Opposition: `/Users/crownberry/Projects/magic-overflow/module/dice/opposition-roll-dialog.mjs`
  - Magic: `/Users/crownberry/Projects/magic-overflow/module/dice/magic-roll-dialog.mjs`
  - Roll evaluation: `/Users/crownberry/Projects/magic-overflow/module/dice/magic-overflow-roll.mjs`
- Magic calculator dialog:
  - Logic: `/Users/crownberry/Projects/magic-overflow/module/helpers/magic-calculator.mjs`
  - UI: `/Users/crownberry/Projects/magic-overflow/module/documents/magic-calculator-dialog.mjs`, `/Users/crownberry/Projects/magic-overflow/templates/magic-calculator-dialog.hbs`
- Compendium data: `/Users/crownberry/Projects/magic-overflow/pack/talents.json`

## Checklist

### Implemented
- [x] Character actor sheet with tabs (proficiencies, magic, bio), plus overflow/money/resilience tracks and consequences UI.
- [x] Talent and spell item sheets with description editing.
- [x] Actor data model with skills/backgrounds/knowledge/resilience/magic/overflow/money and derived resilience max.
- [x] Dice dialogs and roll evaluation for risk, opposition, and magic (d8 pool, minor/major/overflow counting).
- [x] Overflow track auto-increment on rolls and chat feedback when full.
- [x] Magic calculator for circle costs (school/word/labels) with separate dialog.
- [x] Basic localization keys for UI (English).
- [x] Talents compendium with a few entries.

### Implemented But Needs Changes / Review
- [ ] Domain model terms (skills/backgrounds/knowledge) do not match the quick-start document list and likely need renaming/restructuring.
- [ ] Magic word list and circle costs in `/Users/crownberry/Projects/magic-overflow/module/helpers/magic-calculator.mjs` do not match the quick-start values.
- [ ] Magic roll success threshold uses floor for half-circles; rules say half rounds up.
- [ ] Opposition roll formula uses current resilience track value as dice count; verify against rules intent (stat vs filled boxes).
- [ ] Fortune/misfortune are UI checkboxes only; actor state (`system.state`) is not used anywhere.
- [ ] Consequences data schema is `Array<String>` but UI stores objects `{active,text}`.
- [ ] Talent data model lacks `source`, but templates and compendium expect it.
- [ ] Spell data model has fields (school/word/labels/cost) but spell sheet does not expose them.
- [ ] Magic calculator is not wired to spell items or the magic roll dialog to auto-fill circles.
- [ ] system.json initiative is `1d8`, but rules indicate a Coordination risk roll; currently no initiative logic.
- [ ] Localization content is English-only while system content is Russian; likely need RU locale.

### Not Implemented Yet (Based on Rules/Docs)
- [ ] Archetype system (selection, starting proficiencies/knowledge/resilience/talents) beyond a free-form text field.
- [ ] Flashback/"Forethought" mechanic and its cost rules.
- [ ] Rituals, potions, and artifacts as distinct item types and workflows.
- [ ] NPC actor type (data model + sheet) even though it is declared in `system.json`.
- [ ] Combat/encounter structure beyond basic rolls (initiative order management, rounds).
- [ ] Development/advancement workflow after overflow (beyond manual tracking).
- [ ] Rules-driven limits (max schools/words/skills/specializations, money capacity, potion/artefact limits) are not enforced.
- [ ] Spell/ritual/potion compendiums and library content beyond the few talents.

