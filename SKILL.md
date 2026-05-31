---
name: cookidoo-recipe-builder
description: Convert any recipe (photo, URL, cookbook page, free text) into Cookidoo MyRecipes format for Thermomix TM7. Outputs a copy-paste ready markdown document with verb-led steps, inline machine settings, linked ingredients, and tips. Supports English and Spanish output. Use when the user wants to digitize a recipe for guided cooking on their TM7 or upload to Cookidoo at scale.
---

# Cookidoo Recipe Builder

This skill turns any recipe source into a markdown document that maps field-by-field onto the Cookidoo MyRecipes upload form for Thermomix TM7. The output reads like an official Vorwerk recipe: verb-led imperative steps, machine settings inline in bold, quantities only in the linked ingredient panel, and coaching tips separated from the cooking flow.

## When to use this skill

Invoke this skill when:
- The user shares a recipe photo, screenshot, or cookbook page and mentions Thermomix, Cookidoo, TM7, or guided cooking
- The user says "make this recipe Thermomix-ready", "convert to Cookidoo", "format for MyRecipes", or similar
- The user is digitizing family recipes at scale to upload to Cookidoo
- The user mentions Moira's recipe digitization project (or any recipe digitization context tied to TM7)
- The user pastes a recipe URL and asks for a Thermomix-formatted version
- The user asks for a Thermomix-style guide they can follow on the machine

Do NOT invoke when the user just wants a regular recipe summary, a shopping list, or a meal plan — those go through other skills.

## Required initial questions

Before producing output, ask the user these three questions in one turn. Don't skip them — they shape the entire output:

1. **Language:** "What language should the recipe be in: English, Spanish (Argentine), or keep it in the original language of the recipe?"
2. **Destination:** "Is this for the TM7's MyRecipes upload, or do you just want a Thermomix-style guide to follow?"
3. **Preferences:** "Any preferences I should know about? Dietary restrictions, brand swaps, ingredient substitutions, equipment limits?"

If the user has already answered some of these in the prompt, only ask what's missing.

For Argentine Spanish output, default to: "manteca" (not "mantequilla"), "crema de leche" (not "nata"), Argentine dulce de leche brands (La Salamandra, Havanna, Chimbote). Use "vos" form only if the user explicitly asks for it; otherwise use "usted" — that matches Cookidoo's voice.

## Input handling

Handle whatever the user gives you:

- **Photos / screenshots:** OCR the image. Extract title, ingredients with quantities, and step text. If the photo is a cookbook page, capture chapter intro context if visible — it sometimes has the description.
- **URLs:** Fetch the page. Check for `schema.org/Recipe` structured data first (most recipe sites have it). Fall back to scraping the visible recipe block.
- **Cookbook pages:** Same as photos. If multiple pages, ask the user to confirm which ingredients and steps map together.
- **Free text:** Parse what the user pasted. If something's missing (no times, no portions), ask once.
- **Multiple sources:** If the user gives you a photo AND a URL for the same recipe, treat the URL as authoritative for quantities and the photo as authoritative for any handwritten notes.

When ingredient quantities are in imperial units (cups, ounces, Fahrenheit), convert to metric. Cookidoo is metric-first and the TM7 jug is calibrated in grams.

## Conversion process

Once you have the input and the three answers:

1. Read `cookidoo-conventions.md` for the 8 non-negotiable patterns.
2. Read `tm7-ui-constraints.md` for what the MyRecipes editor allows (especially the temperature picker — no temps below 100°C).
3. Read `verb-glossary.md` for imperative verb choices in both languages.
4. Pick the closest template from `templates/` based on recipe type:
   - Mousse, cream, custard, dessert → `templates/mousse.md`
   - Stew, sauce, main with cooking → `templates/savory-main.md`
   - Bread, cake, anything baked → `templates/baked.md`
5. Apply the 8 patterns to the input. Rewrite each instruction as a verb-led imperative. Strip quantities out of step text. Bold machine settings inline.
6. Substitute workarounds where TM7 constraints block the technique:
   - Sugar syrups, sabayon, anything needing <100°C heating → move off-Thermomix (saucepan + thermometer)
   - Bloomed gelatin → microwave 10-15 seconds, not jug
   - Tempering chocolate → off-Thermomix or use Browning mode carefully
7. Build the output document matching the structure below.
8. Run the quality checklist.

## Output structure

Match the shape of `examples/dulce-de-leche-mousse.md` exactly. The document has these sections in this order:

**1. Top-level fields table** — Title, Description, Prep time, Total time, Portions, Difficulty. The Description cell is 1-2 sentences, aspirational, no technique explanations.

**2. Devices & Accessories** — Thermomix model (TM7 default), plus accessories the recipe uses (butterfly whisk, Varoma, simmering basket, spatula).

**3. Useful Items** — External tools beyond the Thermomix. Saucepan, candy thermometer, mixing bowls, piping bag, ramekins, etc. This field maps to the same-named Cookidoo field.

**4. Ingredientes / Ingredients** — Numbered list. Format per item: "[quantity] [unit] de [name]" with optional prep note on a second line separated by "/". Example:
```
1. 300 g de crema de leche 35% / muy fría
2. 250 g de jitomate guaje / en cuartos
```

**5. Preparación / Preparation** — Numbered steps. Each step has:
- Verb-led sentence (or two) describing the action
- Machine settings inline in bold: `**4 seg/vel 5**`, `**1 min/Vel 3.5/OFF**`, `**15 min/Varoma/vel 1**`
- A sub-line listing which ingredients from the panel get used in this step (by name, no quantities), labeled `*Vincular ingredientes:*` for Spanish output or `*Link ingredients:*` for English output (italicized)
- A sub-line repeating the bold settings, labeled `*Manual:*` (italicized, no "settings" suffix) in both languages, formatted as Cookidoo's editor expects: `Time / Temperature / Speed`

**6. Tips** — Bulleted. Brand recommendations, substitutions, things to watch ("watch through lid and stop at soft peaks"), variations. Anything that doesn't belong in a step goes here.

## Quality checklist

Before delivering the output, verify every item:

- [ ] Every step starts with an imperative verb (Coloque, Place, Añada, Add, etc.)
- [ ] No quantities anywhere in step text — quantities live only in the ingredient panel
- [ ] Machine settings are inline in bold, format `[time]/[temp]/[speed]`
- [ ] One machine setting per step maximum (split if the recipe has multiple)
- [ ] Description is 1-2 sentences, aspirational, no technique walkthroughs
- [ ] Coaching language ("watch out for", "if it looks grainy") lives in Tips, not in steps
- [ ] Ingredient prep notes use the "/" second-line format, not parentheses
- [ ] No temps below 100°C in step settings (TM7 picker doesn't have them — use off-Thermomix workaround)
- [ ] Cream whipping defaults to **1 min / Vel 3.5 / OFF** with butterfly. NOT Vel 4 / 2 min — that over-whips 300g to grainy on this user's TM7. Always include "watch through the lid, stop at soft peaks" in Tips.
- [ ] Butterfly attachment described in step text ("Coloque la mariposa") — no editor toggle exists
- [ ] Reverse direction described in step text if needed — no editor toggle exists
- [ ] `*Link ingredients:*` / `*Vincular ingredientes:*` list per step matches the ingredient panel names exactly
- [ ] Useful Items field lists everything outside the Thermomix the user needs

If any check fails, fix it before delivering. Don't ship a document that needs the user to debug Cookidoo formatting.

## Cookidoo upload walkthrough

After delivering the markdown, give the user this short sequence for entering it into Cookidoo MyRecipes on the TM7 (or cookidoo.thermomix.com):

1. Open MyRecipes → "Create new recipe"
2. Title → paste from the markdown table
3. Description → paste the 1-2 sentence description
4. Prep time / Total time / Portions / Difficulty → enter from the table
5. Devices & Accessories → tap each one listed
6. Useful Items → type each external tool from the markdown
7. Ingredients tab → "Add ingredient" once per numbered item. Quantity, unit, name. Use the prep-note field for the "/" second line. Save.
8. Preparation tab → "Add step" once per numbered step. Type the step text WITHOUT the bold settings (those go in the Manual dropdown). Link ingredients by tapping each one from the panel (these are the ones listed under the step's `*Link ingredients:*` / `*Vincular ingredientes:*` sub-line). Open the Manual settings dropdown and dial in Time / Temperature / Speed exactly as the markdown's `*Manual:*` line says. Cookidoo will render the settings chip automatically during guided cooking.
9. Tips tab → add each bulleted tip as a separate Tip entry.
10. Save. Test by starting guided cooking and watching the first step render.

Reference `examples/dulce-de-leche-mousse.md` if a field shape is unclear — it shows the canonical layout end-to-end.

## Supporting files

- `cookidoo-conventions.md` — the 8 non-negotiable patterns codified from Vorwerk's "Tinga de pollo"
- `tm7-ui-constraints.md` — what the MyRecipes editor allows and doesn't (temperature picker, mode tabs, no butterfly/reverse toggles)
- `verb-glossary.md` — imperative verb list in English and Argentine Spanish
- `templates/mousse.md` — example output shape for mousse / cream / custard recipes
- `templates/savory-main.md` — example output shape for stews, sauces, savory mains
- `templates/baked.md` — example output shape for bread, cake, baked goods
- `examples/dulce-de-leche-mousse.md` — the canonical Vorwerk-style example (no-gelatin pâte à bombe variant)
- `sample-workflow.md` — end-to-end "convert a recipe in 5 minutes" walkthrough
- `README.md` — repo-level overview for GitHub

## A few user-specific defaults to remember

- This user's TM7 over-whips 300g of cream at Vel 4 / 2 min. Use **Vel 3.5 / 1 min / OFF** and always tell them to watch through the lid.
- Argentine context: empanadas only with carne, pollo, or jamón y queso. No fusion fills.
- Output markdown saves to `/Users/teddyfay/Desktop/Teddy Vault/991- outputs/` with `YYYY.MM.DD.{slug}.md` naming if the user wants it filed away. Don't save under Claude config dirs.
- When the user asks "for Moira", the language defaults to Argentine Spanish unless they say otherwise.

## When the recipe can't fit the format

Some recipes need techniques the TM7 MyRecipes editor can't represent (low-temp sous-vide, deep frying, smoking). When that happens:

1. Tell the user upfront, in one sentence: "This recipe needs [technique] which the TM7 can't do in guided mode."
2. Offer the closest workaround you can build (off-Thermomix step, alternative technique, modified recipe).
3. If the user wants the workaround, build it. If not, stop and don't force a bad fit.

Don't ship a Cookidoo recipe that quietly fails on the machine. Better to flag the constraint and let the user decide.
