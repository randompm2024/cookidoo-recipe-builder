# Cookidoo Recipe Builder

A Claude skill that converts any recipe into Thermomix TM7 Cookidoo MyRecipes format. Bilingual (English + Spanish). Made for at-scale recipe digitization.

## The problem

Custom recipes in Cookidoo MyRecipes usually look amateur next to Vorwerk's official recipes. Steps turn into walls of text. Quantities get jammed into step descriptions instead of the ingredient panel. Machine settings sit buried in prose instead of rendering as guided-cooking chips.

This skill codifies the conventions Vorwerk uses (verb-led steps, bold inline settings, separate ingredient prep notes, short aspirational descriptions) and produces output that matches their professional style. The output is markdown you copy-paste field-by-field into the Cookidoo recipe builder.

## What it does

- Takes any recipe (photo, URL, cookbook page, free text) as input
- Asks 3 setup questions (language, output mode, user preferences)
- Produces a markdown document ready to copy-paste into Cookidoo MyRecipes

## Quick start

If you're new to Claude skills:

1. **Install:** Copy the `cookidoo-recipe-builder/` folder to your Claude skills directory, or invoke it directly from Claude Code in any project that knows where it lives.
2. **Invoke:** Open Claude and say something like *"use cookidoo-recipe-builder to convert this recipe: [paste recipe text, URL, or attach a photo]"*.
3. **Follow the prompts.** The skill will ask you which language you want output in, whether you want a quick pass or a full reformat, and any user-specific preferences.
4. **Copy into Cookidoo.** Open MyRecipes on cookidoo.com or your TM7, and paste each field from the markdown output (title, description, ingredients, steps, tips, useful items).

That's it. No build step, no install dependencies beyond Claude itself.

## What's in the box

| File | Purpose |
|------|---------|
| `SKILL.md` | Skill entry point. Describes when to invoke and the end-to-end flow. |
| `cookidoo-conventions.md` | The 8 Vorwerk recipe patterns codified from official recipes. |
| `tm7-ui-constraints.md` | What the MyRecipes editor allows (temperature ranges, missing toggles, etc.). |
| `verb-glossary.md` | Imperative verbs in Spanish + English for step authoring. |
| `templates/` | Sample outputs for mousse, savory main, baked good. |
| `examples/` | Canonical example: dulce de leche pâte à bombe mousse. |
| `sample-workflow.md` | End-to-end how-to with a real example. |

## The 8 Vorwerk conventions (summary)

1. Each step starts with an imperative verb (Coloque, Añada, Pique / Place, Add, Chop).
2. Steps are 1-2 sentences max.
3. Machine settings appear inline in bold using the format `**4 seg/vel 5**` or `**15 min/Varoma/vel 1**`.
4. Quantities never appear in step text. They live in the ingredient panel.
5. One machine setting per step (or zero).
6. Ingredient format: `[quantity] [unit] de [name]` with optional prep note on a second line.
7. Description: short and aspirational, 1-2 sentences. Sells the dish.
8. Tips section: bulleted, practical guidance (brands, substitutions, what to watch for).

The full reasoning, examples, and edge cases live in `cookidoo-conventions.md`.

## TM7 editor constraints (the gotchas)

A few things the MyRecipes editor doesn't let you do, and how the skill works around them:

- **Temperature picker:** Only OFF or 100°C to 220°C in fixed steps. No 37°C, 40°C, 60°C, 80°C. Classical sabayon inside the jug isn't possible.
- **No butterfly toggle.** You describe it in the step text. The TM7 enforces max speed 4 when the butterfly is mounted.
- **No reverse-direction toggle.** Describe in step text.
- **Workarounds:** Cook sugar syrups in a saucepan off-Thermomix. Use room-temp ingredients where possible. Microwave gelatin for 10-15 seconds.

The skill flags these workarounds automatically and adds the right tools to the "Useful Items" field.

## Languages supported

- English
- Spanish (Argentine by default, adaptable to peninsular or Mexican)
- Source-language passthrough (give it a French recipe, get French output)

Spanish defaults to Argentine vocabulary: *manteca* (not *mantequilla*), *crema de leche* (not *nata*), *dulce de leche* with Argentine brand suggestions (La Salamandra, Havanna, Chimbote). Override at setup if you want a different regional dialect.

## Canonical example

The reference recipe lives at `examples/dulce-de-leche-mousse.md`. It's a no-gelatin Argentine dulce de leche mousse that uses the pâte à bombe technique. It demonstrates:

- Sugar syrup cooked off-Thermomix (works around the no-low-temp constraint)
- "Useful Items" field populated with external tools (saucepan, thermometer, bowls)
- Verb-led steps with inline bold machine settings
- Cream whipping at **1 min / vel 3.5 / OFF** (the user-calibrated setting after over-whipping at vel 4 / 2 min)
- Whole eggs + yolks instead of gelatin

If you're authoring a new recipe and want to see what "done right" looks like, start there.

## Origin story

Built iteratively while debugging a custom dulce de leche mousse on a TM7. The first draft had wall-of-text steps and quantities baked into the prose. Side-by-side with Vorwerk's official *Tinga de pollo*, the gap was obvious. The conventions in this skill are the result of reverse-engineering that gap, recipe by recipe, until custom output stopped looking like a fan edit and started looking like Vorwerk wrote it.

## Contributing

If you find a Vorwerk convention I missed, open an issue with a screenshot from an official Cookidoo recipe showing the pattern. Real evidence beats opinion.

If you want to add templates for other recipe types (sauces, soups, fermentation, doughs, ice creams), PRs welcome. Follow the shape of the existing templates in `templates/` and reference at least one official Vorwerk recipe that uses the pattern you're modeling.

Bug reports: include the recipe you fed in, the output you got, and what you expected. Screenshots of the Cookidoo editor are gold.

## License

MIT. Use it, fork it, ship it. If you build something cool on top, I'd love to hear about it.

## Acknowledgments

- Anthropic Claude, for being the substrate this skill runs on.
- The Vorwerk Thermomix Cookidoo team, for setting a recipe-authoring bar worth copying.
- Argentine pastry tradition, for the dulce de leche mousse that started this whole thing.
