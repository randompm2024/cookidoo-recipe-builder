# Changelog

All notable changes to cookidoo-recipe-builder.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.0] - 2026-05-31

### Added
- 3-action UI flow per step (Type / Fan / Scale) replaces the v0.1.0 markdown-block per-step format
- "What NOT to do (failure modes)" section in cookidoo-conventions.md
- Pattern 9 in conventions: "Output is action-oriented, not block-oriented"
- Tips entry rule: each tip is a separate entry, not a paragraph with dashes
- Anti-pattern section in sample-workflow.md
- LICENSE file (MIT)

### Changed
- All templates (mousse, savory-main, baked) rewritten with the 3-action format
- examples/dulce-de-leche-mousse.md rewritten in 3-action format
- sample-workflow.md uses a new example recipe with explicit 3-action walkthrough
- SKILL.md output spec describes 3-action structure, not markdown block

### Fixed
- Wall-of-text failure mode where users pasted markdown blocks into one Cookidoo "Describe step" field, never setting structured data
- Quantity-in-step-text duplication artifacts (e.g., "vainillavainilla")
- Tips rendering as plain paragraph with dashes instead of bulleted list

### Learned
- Cookidoo's MyRecipes editor has TWO entry surfaces per step: prose in the text field AND structured data in the fan/scale dropdowns. The output format must drive users to use both, not just paste prose.

## [0.1.0] - 2026-05-31

### Added
- Initial skill scaffold: SKILL.md, cookidoo-conventions.md, tm7-ui-constraints.md, verb-glossary.md
- Templates for mousse, savory-main, baked good
- Canonical example: dulce de leche pâte à bombe mousse
- Sample workflow doc with end-to-end conversion guide
- 8 Vorwerk recipe patterns codified from official "Tinga de pollo" recipe
- TM7 UI constraints documented (temperature picker, no butterfly toggle, no reverse toggle, available Modes)
- Verb glossary with imperative verbs in Spanish + English by recipe phase
- README and bilingual support (English + Spanish, Argentine vocabulary default)

### Learned
- Vorwerk's official recipes use a specific style: imperative verbs, 1-2 sentence steps, bold inline settings, ingredients linked separately
- TM7 MyRecipes editor only allows temperatures OFF or 100°C and up — no low-temp sabayon possible inside the jug
- The butterfly attachment is physical, not a toggle in the editor
