---
name: cookidoo-recipe-builder
version: 0.2.0
description: Convert any recipe (photo, URL, cookbook page, free text) into Cookidoo MyRecipes format for Thermomix TM7. Outputs a step-by-step UI walkthrough where each preparation step is broken into 3 discrete actions (type prose / tap fan icon / tap scale icon) the user performs in the Cookidoo editor. Supports English and Argentine Spanish output. Use when the user wants to digitize a recipe for guided cooking on their TM7 or upload to Cookidoo at scale.
---

# Cookidoo Recipe Builder

This skill turns any recipe source into a copy-paste walkthrough that maps field-by-field onto the Cookidoo MyRecipes upload form for Thermomix TM7. The output is NOT a single markdown block per step. Each preparation step is broken into three separate UI actions the user performs in the Cookidoo editor — typing prose, tapping the fan icon to set Time/Temperature/Speed dropdowns, and tapping the scale icon to link ingredients. This structure forces the user to actually populate Cookidoo's machine-readable fields instead of dumping everything as plain text.

## What the skill produces

For every preparation step, the output looks like this:

```
### Step 1

🅰 **TYPE** this into "Describe step":
> Coloque la mariposa, la crema y la vainilla en el vaso, bata **1 min/vel 3.5** hasta picos suaves. Transfiera a un bol y refrigere. Retire la mariposa, lave y seque el vaso.

🅱 **TAP the fan icon** → Manual tab → Time: **1** min **0** sec / Temperature: **OFF** / Speed: **3.5** → green check

🅲 **TAP the scale icon** → Linked tab → check **crema de leche** + **extracto de vainilla** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.
```

Three discrete actions per step, each marked with a colored circled letter. The user sees exactly which physical interaction to perform with the Cookidoo UI. If a step has no Thermomix action, 🅱 says `SKIP (no Thermomix action)`. If a step uses no ingredients from the panel, 🅲 says `SKIP`.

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
5. Apply the 8 patterns to the input. Rewrite each instruction as a verb-led imperative. Strip quantities out of step text. Bold machine settings inline using `**`.
6. Substitute workarounds where TM7 constraints block the technique:
   - Sugar syrups, sabayon, anything needing <100°C heating → move off-Thermomix (saucepan + thermometer)
   - Bloomed gelatin → microwave 10-15 seconds, not jug
   - Tempering chocolate → off-Thermomix or use Browning mode carefully
7. Break each step into the 3-action UI structure (🅰 / 🅱 / 🅲) described below.
8. Run the quality checklist.

## Output structure

The output document has these sections in this order:

**1. Top-level fields** — Title, Description (1-2 sentences, aspirational, no technique explanations), Preparation time, Total time, Portions, Difficulty. Present these as a list the user reads top to bottom and types into Cookidoo in that exact order.

**2. Devices & Accessories** — Thermomix model (TM7 default), plus accessories the recipe uses (butterfly whisk / mariposa, Varoma, simmering basket, spatula). If the Mariposa isn't shown by default in Cookidoo, tell the user to add it via Edit.

**3. Useful Items** — External tools beyond the Thermomix. Saucepan, candy thermometer, mixing bowls, piping bag, ramekins, etc.

**4. Ingredientes / Ingredients** — Numbered list. Format per item: "[quantity] [unit] de [name]" with optional prep note on a second line separated by "/". Each row gets entered separately in Cookidoo. Example:
```
1. 300 g de crema de leche 35% / muy fría
2. 250 g de jitomate guaje / en cuartos
```

**5. Preparación / Preparation** — Numbered steps. Each step is a 3-action UI block, NOT a markdown paragraph. Every step has exactly this shape:

```
### Step N

🅰 **TYPE** this into "Describe step":
> [verb-led prose sentence(s), 1-2 sentences max, ingredients by NAME only, no quantities, with bold machine settings inline if used]

🅱 **TAP the fan icon** → Manual tab → Time: **M** min **S** sec / Temperature: **OFF or value°C** / Speed: **value** → green check
[OR if no Thermomix action: 🅱 SKIP (no Thermomix action)]

🅲 **TAP the scale icon** → Linked tab → check **[ingredient name]** + **[ingredient name]** → green check
[OR if no linked ingredients: 🅲 SKIP]

✅ Tap green check to confirm. Tap "+" to add the next step.
```

Rules for the 🅰 prose:
- Starts with an imperative verb (Coloque, Place, Añada, Add, Bata, Whisk, etc.)
- 1-2 sentences max
- Ingredient NAMES only, no quantities anywhere
- Bold machine settings inline using `**` markdown (e.g., "bata **1 min/vel 3.5**") — these render bold visually but do NOT populate the Cookidoo settings chip; only 🅱 does that
- Does NOT contain "Vincular ingredientes:" or "Manual:" labels — those were v0.1.0 markers that the user accidentally typed into the prose field; v0.2.0 removes them entirely
- Butterfly placement ("Coloque la mariposa") and reverse direction must be described in the prose, since no editor toggle exists

Rules for the 🅱 fan icon:
- Maps to the "Add setting" modal opened by the fan/windmill icon
- Time: explicit minutes AND seconds (Cookidoo has separate fields)
- Temperature: OFF, or a value from 100-220°C (TM7 picker has nothing below 100°C)
- Speed: 0.5-10, or "slow stir" icon (described as "slow stir")
- One setting per step maximum. If the original instruction has two settings, split into two steps.

Rules for the 🅲 scale icon:
- Maps to the "Ingredients" modal opened by the dumbbell/scale icon
- List the ingredient names exactly as they appear in the ingredient panel
- This is what creates the linked ingredient chips during guided cooking

**6. Tips** — Bulleted. Each tip becomes a SEPARATE entry in Cookidoo's Tips field (the Tips section has a "+" button to add each tip one at a time). Never collapse tips into a single paragraph with `-` characters — Cookidoo renders those as plain text dashes, not a list.

## Top-of-recipe entry order

Tell the user to enter Cookidoo fields in this exact order to minimize re-edits and back-buttoning. Works for any recipe:

1. Title
2. Description (the short aspirational one)
3. Preparation time
4. Total time
5. Portions
6. Difficulty
7. Devices & Accessories (add Mariposa via Edit if needed)
8. Useful Items
9. Ingredients (each row separately, prep notes after "/")
10. Preparation steps (each step is 3 actions as above)
11. Tips (each tip a separate entry)
12. Save

## Quality checklist

Before delivering the output, verify every item:

- [ ] Every step's 🅰 prose starts with an imperative verb (Coloque, Place, Añada, Add, etc.)
- [ ] 🅰 prose contains NO quantities anywhere — ingredients appear by name only
- [ ] 🅰 prose contains NO "Manual:" label, NO "Vincular ingredientes:" label, NO "Link ingredients:" label — those v0.1.0 markers caused users to type them as literal text into Cookidoo
- [ ] Each step has an explicit 🅱 fan icon block — either a real Time/Temp/Speed setting or an explicit `SKIP (no Thermomix action)` marker
- [ ] Each step has an explicit 🅲 scale icon block — either a list of linked ingredient names or an explicit `SKIP` marker
- [ ] One machine setting per step maximum (split the step if the original instruction packs two)
- [ ] Each step packs no more than 3-4 physical actions in the 🅰 prose. If a step has insert butterfly + add ingredient + add ingredient + whip + transfer + remove butterfly + rinse, split it
- [ ] Description is 1-2 sentences, aspirational, no technique walkthroughs
- [ ] Coaching language ("watch out for", "if it looks grainy") lives in Tips, not in steps
- [ ] Ingredient prep notes use the "/" second-line format, not parentheses
- [ ] No temps below 100°C in any 🅱 block (TM7 picker doesn't have them — use off-Thermomix workaround)
- [ ] Cream whipping defaults to **🅱 Time 1 min / Temp OFF / Speed 3.5** with butterfly. NOT Vel 4 / 2 min — that over-whips 300g to grainy on this user's TM7. Always include "watch through the lid, stop at soft peaks, can come earlier than the timer" in Tips.
- [ ] Butterfly attachment described in 🅰 prose ("Coloque la mariposa") — no editor toggle exists
- [ ] Reverse direction described in 🅰 prose if needed — no editor toggle exists
- [ ] 🅲 ingredient names match the ingredient panel names exactly (no typos, no "vainillavainilla" doubling)
- [ ] Useful Items field lists everything outside the Thermomix the user needs
- [ ] Tips are each a separate bullet (not a paragraph), so the user enters them one-by-one into the Cookidoo Tips "+" entries

If any check fails, fix it before delivering. Don't ship a document that needs the user to debug Cookidoo formatting on the machine.

## Cookidoo upload walkthrough

For every step, the user performs 3 SEPARATE UI actions in Cookidoo MyRecipes, in this exact order:

1. **🅰 TYPE prose** into the "Describe step" text field — paste the prose from the 🅰 line of the output. Do not paste the labels or the settings; just the prose sentence(s).
2. **🅱 TAP the fan icon** (windmill-shaped, opens the "Add setting" modal) → switch to Manual tab → enter the Time minutes and seconds in the number fields → pick Temperature from the dropdown (OFF or 100-220°C) → pick Speed from the dropdown (0.5-10 or slow-stir icon) → tap the green check to save. SKIP this entire action if 🅱 says SKIP.
3. **🅲 TAP the scale icon** (dumbbell-shaped, opens the "Ingredients" modal) → switch to Linked tab → check the boxes for the ingredient names listed on the 🅲 line → tap green check to save. SKIP if 🅲 says SKIP.

Then tap the green check at the bottom of the step to confirm. Tap "+" to add the next step. Repeat for every numbered step in the output.

The skill output must make all 3 actions visually distinct using the 🅰 / 🅱 / 🅲 markers. The user should NEVER be left guessing whether something belongs in the prose field, the fan modal, or the scale modal. Every step in the output must have all three markers present, even if one or two are SKIP.

For the top-of-recipe fields (Title through Useful Items) and the Ingredients tab, the user enters those once in the order listed under "Top-of-recipe entry order" above. Save. Then test by starting guided cooking on the first step and watching the settings chip and ingredient chips render.

Reference `examples/dulce-de-leche-mousse.md` if a field shape is unclear — it shows the canonical 3-action layout end-to-end.

## Common failure modes

The v0.1.0 output produced a single markdown block per step like this:

```
**Step 1.** Coloque la mariposa, la crema y la vainilla en el vaso, bata **1 min/vel 3.5** hasta picos suaves. Transfiera a un bol y refrigere.
- *Vincular ingredientes:* crema de leche, extracto de vainilla
- *Manual:* 1:00 / OFF / Vel 3.5
```

Real users pasted that entire block — including the labels — into Cookidoo's "Describe step" text field. The wall-of-text failure looked like this:

- **Settings chip never rendered.** The `**1 min/vel 3.5**` rendered as bold inline text in the prose, but Cookidoo's guided-cooking settings chip only appears when the user opens the Manual dropdown via the fan icon. The user never opened the fan icon, so no chip ever showed up during guided cooking.
- **Labels became literal text.** The "*Vincular ingredientes:*" and "*Manual:*" labels rendered as visible italic text inside the recipe step. Recipes shipped with "Vincular ingredientes:" and "Manual:" as visible captions, looking broken.
- **Ingredients weren't linked.** The user never opened the scale icon, so no ingredient chips appeared in guided cooking — the linked-ingredient feature was entirely unused.
- **Quantity duplication artifacts.** When step prose embedded quantities AND the ingredient names overlapped with retyped nouns, the user saw artifacts like "vainillavainilla" or "crema de lecheLeche" in the final recipe.
- **Tips collapsed.** Users pasted a single paragraph with `-` characters into the Tips field. Cookidoo rendered the dashes as plain text, not as a bulleted list, so all tips ran together as one block.
- **Overpacked early steps.** Steps 1-4 in the v0.1.0 mousse output packed 6-7 actions each (insert butterfly + add + add + whip + transfer + remove butterfly + rinse). The user couldn't follow a single step on the machine without losing place.

The v0.2.0 3-action structure prevents all of these:

- **🅰 / 🅱 / 🅲 markers** force the user to look at three separate UI controls. They can't accidentally paste the fan content into the prose field because the prose field is clearly marked 🅰.
- **No "Manual:" or "Vincular ingredientes:" labels in 🅰 prose** — those words never appear in the prose the user types.
- **Explicit SKIP markers on 🅱 and 🅲** confirm "no action needed here" so the user doesn't wonder if they missed something.
- **Quantities live only in the Ingredients panel**, never in 🅰 prose, so no "vainillavainilla" duplication.
- **Tips are explicitly bulleted with "each tip a separate entry"** in the walkthrough, so the user uses the "+" button per tip.
- **Quality checklist caps a step at 3-4 physical actions**, forcing the model to split overpacked steps before delivery.

## Supporting files

- `cookidoo-conventions.md` — the 8 non-negotiable patterns codified from Vorwerk's "Tinga de pollo"
- `tm7-ui-constraints.md` — what the MyRecipes editor allows and doesn't (temperature picker, mode tabs, no butterfly/reverse toggles, fan icon, scale icon)
- `verb-glossary.md` — imperative verb list in English and Argentine Spanish
- `templates/mousse.md` — example output shape for mousse / cream / custard recipes (3-action format)
- `templates/savory-main.md` — example output shape for stews, sauces, savory mains (3-action format)
- `templates/baked.md` — example output shape for bread, cake, baked goods (3-action format)
- `examples/dulce-de-leche-mousse.md` — the canonical Vorwerk-style example in v0.2.0 3-action format (no-gelatin pâte à bombe variant)
- `sample-workflow.md` — end-to-end "convert a recipe in 5 minutes" walkthrough
- `README.md` — repo-level overview for GitHub

## A few user-specific defaults to remember

- This user's TM7 over-whips 300g of cream at Vel 4 / 2 min. Use 🅱 Time 1 min / Temp OFF / Speed 3.5 and always tell them to watch through the lid.
- Argentine context: empanadas only with carne, pollo, or jamón y queso. No fusion fills.
- Output markdown saves to `/Users/teddyfay/Desktop/Teddy Vault/991- outputs/` with `YYYY.MM.DD.{slug}.md` naming if the user wants it filed away. Don't save under Claude config dirs.
- When the user asks "for Moira", the language defaults to Argentine Spanish unless they say otherwise.

## When the recipe can't fit the format

Some recipes need techniques the TM7 MyRecipes editor can't represent (low-temp sous-vide, deep frying, smoking). When that happens:

1. Tell the user upfront, in one sentence: "This recipe needs [technique] which the TM7 can't do in guided mode."
2. Offer the closest workaround you can build (off-Thermomix step, alternative technique, modified recipe).
3. If the user wants the workaround, build it as 🅱 SKIP steps with the off-Thermomix action in the 🅰 prose. If the user doesn't want a workaround, stop and don't force a bad fit.

Don't ship a Cookidoo recipe that quietly fails on the machine. Better to flag the constraint and let the user decide.
