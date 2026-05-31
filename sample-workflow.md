# Sample workflow: from recipe photo to Cookidoo MyRecipes in 5 minutes (v0.2.0)

This is the end-to-end walkthrough for turning any recipe (cookbook page, blog URL, photo of grandma's index card, a text someone Slacked you) into a properly formatted Cookidoo MyRecipes entry that runs as guided cooking on your TM7.

If you've never used this skill, start here. If you've used it once and just need a reminder of the field mappings, jump to "Step 5: Enter the recipe into Cookidoo" below.

---

## STOP — read this first

**Do NOT paste a step's markdown block into one field. Each step is 3 separate UI actions in Cookidoo.**

Every preparation step in the skill's output is broken into three actions, in this exact order:

- 🅰 **TYPE** prose into the "Describe step" text field
- 🅱 **TAP the fan icon** (windmill-shaped) → Manual tab → set time / temperature / speed
- 🅲 **TAP the scale icon** (dumbbell-shaped) → Linked tab → check the ingredients used

If you skip 🅱 you get plain text instead of a guided-cooking chip. If you skip 🅲 the TM7 won't tell you how much of what to add. If you paste the whole markdown block into 🅰 you'll end up with literal `*Manual:*` and `*Vincular ingredientes:*` labels showing up in your recipe like a debug log. We've all done it once. Don't do it twice.

---

## What you'll need

- A recipe in any form. Photo, URL, free text pasted into chat, a scan of a cookbook page, or even a voice transcript. The skill handles all of them.
- A Cookidoo subscription (the MyRecipes feature is included in the standard plan).
- A Thermomix TM7. The skill is calibrated for TM7 UI constraints. TM6 owners can still use the output but may need to adjust a few settings the TM7 doesn't expose.
- Claude with the `cookidoo-recipe-builder` skill loaded.
- About 5 minutes per recipe. Faster once you've done two or three.

That's it. You don't need to know what pâte à bombe is or how to spell "Varoma." The skill knows.

---

## The workflow

### Step 1: Open Claude and invoke the skill

Start a conversation in Claude with the skill loaded, and paste, attach, or describe the recipe. Any of these openings work:

- "Convert this recipe for Cookidoo: [paste recipe text]"
- "Here's a photo of a recipe from my grandma's cookbook. Convert it for the TM7." [attach photo]
- "Turn this URL into Cookidoo format: https://example.com/one-pot-chicken-rice"
- "I want to digitize the chicken and rice from the back of the Knorr box. The recipe is: [describe]"

The skill auto-detects what you've given it (URL, photo, text, etc.) and starts a short conversation to gather the few things it can't infer.

### Step 2: Answer the 3 setup questions

The skill asks three things before generating output:

1. **Language?** English, Spanish, or "match the source." Pick one and stick with it across all your recipes. If you're bilingual like Teddy + Moira, decide upfront whether your Cookidoo library is in English or Spanish. Mixing is a headache later when you're searching.
2. **MyRecipes-ready output, or just a cooking guide?** "MyRecipes-ready" gives you the structured 3-action format ready to enter into the Cookidoo form. "Cooking guide" gives you a casual recipe to read while you cook, no Cookidoo formatting. Default is MyRecipes-ready.
3. **Any preferences I should know about?** First time only. Things like: "we don't eat pork," "Moira hates cilantro," "default cream whipping to 1 min / Vel 3.5 because Vel 4 over-whips on my machine." After you've told the skill once, it remembers.

### Step 3: Claude produces a markdown document

The skill returns a complete markdown file with these sections:

- Header (title + 1-2 sentence aspirational description)
- General fields table (prep time, total time, servings, difficulty)
- Devices & Accessories
- Useful Items (external bowls, thermometers, saucepans, etc.)
- Ingredientes / Ingredients (numbered list with prep notes after "/")
- Preparación / Preparation — each step shown as THREE separate UI actions (🅰 🅱 🅲)
- Tips (each tip on its own line, to be entered as a separate Tip in Cookidoo)

You can read it back, sanity check it, ask for tweaks ("make step 4 less wordy" or "the description sounds too formal"), and iterate before you start typing into Cookidoo.

### Step 4: Open Cookidoo MyRecipes editor

Two options:

- **Browser:** Log into cookidoo.international (or your regional Cookidoo site), tap your profile, go to MyRecipes, hit "Create new recipe." Bigger screen, faster typing, recommended for batch work.
- **TM7 directly:** Open Cookidoo on the TM7, tap MyRecipes, "Create new." Useful if you want to test as you go, but slower because you're typing on a touch keyboard.

Either way, the recipe syncs across devices once saved. Start in the browser, finish on the TM7 if you want.

### Step 5: Enter the recipe into Cookidoo (top-down order)

Type fields into Cookidoo in this exact order. It minimizes re-edits and matches how the form unlocks fields.

1. **Title**
2. **Description** (short aspirational, 1-2 sentences)
3. **Preparation time**
4. **Total time**
5. **Portions**
6. **Difficulty** (Easy / Medium / Advanced — Cookidoo won't save without it)
7. **Devices & Accessories** — add Mariposa (butterfly) via the Edit button if the recipe needs it
8. **Useful Items**
9. **Ingredients** — add each row separately. Quantity, unit, name in the main fields. Anything after `/` in the markdown (e.g., "/ softened" or "/ packed") goes in the "preparation" field underneath that row.
10. **Preparation steps** — each step is 3 actions: 🅰 type / 🅱 fan icon / 🅲 scale icon. Details below.
11. **Tips** — each bullet from the markdown goes in as a SEPARATE Tip entry. Cookidoo has a "+" to add each one individually. Do NOT paste a single paragraph with `-` characters.
12. **Save**

### Step 6: For each preparation step, do 3 UI actions

This is the only part that's different from v0.1.0 and the part most people get wrong. For every step in the markdown:

🅰 **TYPE** the prose from the 🅰 block into the "Describe step" text field. Just the words — the bold setting (e.g., `**5 min/120°C/vel 1**`) renders as bold inline, which is fine. The chip comes from the next step, not from this typing.

🅱 **TAP the fan icon** at the bottom of the step editor. It opens the "Add setting" modal. Go to the Manual tab. Enter the time in the minutes and seconds number fields, pick the temperature from the dropdown (OFF or 100-220 °C), pick the speed from the dropdown (0.5-10 or the slow-stir icon). Tap the green check. A chip appears at the bottom of your step. If the 🅱 block says SKIP, don't open the fan icon for that step.

🅲 **TAP the scale icon** next to the fan icon. It opens the "Ingredients" modal. Switch to the Linked tab. Check the boxes for the ingredients used in this step (only the ones from the recipe's ingredient panel — not utensils, not pre-set bowls). Tap the green check. The TM7 will now prompt "Add: X g [ingredient]" right at this step during guided cooking. If the 🅲 block says SKIP, don't open the scale icon for that step.

After all three actions, tap the green check at the bottom of the step editor to confirm. Tap the "+" to add the next step.

### Step 7: Save the recipe in Cookidoo

Hit Save. Cookidoo validates the recipe and syncs to your TM7 within a few seconds (assuming the TM7 is on WiFi). If validation fails, it's almost always because: (a) you forgot to set Difficulty, (b) you forgot to fill in a time field, or (c) one of your steps has a machine setting chip but no description text. Fix and re-save.

### Step 8: Cook it

On the TM7, open Cookidoo, find your recipe under MyRecipes, tap it, hit "Start cooking." The TM7 walks you through each step with the linked ingredients prompted and the machine settings pre-loaded. You just confirm and the machine does the rest.

First time you cook a converted recipe, expect 1-2 small tweaks. Maybe the speed is too high, maybe a step needs to be split. Go back to the Cookidoo editor and adjust. Recipes are living documents.

---

## Walkthrough with a real example: One-Pot Chicken and Rice

Let's run the full workflow on a simple savory main so you can see exactly what the new 3-action output looks like.

### The input

Teddy types into Claude:

> Convert this for Cookidoo MyRecipes. Quick weeknight dinner:
>
> One-Pot Chicken and Rice. Serves 4.
>
> 2 tbsp olive oil
> 1 onion, chopped
> 3 cloves garlic, minced
> 500 g boneless chicken thighs, cut into chunks
> 1 tsp smoked paprika
> 1 tsp ground cumin
> 1 red bell pepper, diced
> 300 g long-grain rice
> 600 g chicken stock
> 1 tsp salt
> 1/2 tsp black pepper
> Fresh parsley to garnish
>
> Sauté onion and garlic in oil. Add chicken and spices, brown. Add bell pepper, then rice and stock. Cook 18 min. Rest 5 min. Garnish with parsley.

### The skill's questions

**Claude:** Got it. Three quick questions before I convert:

1. Language: English or Spanish?
2. MyRecipes-ready output (3-action format) or a cooking guide to read?
3. Any preferences? (Teddy's notes carried forward: no raw fish for Moira, Argentine Spanish if Spanish, manteca/crema de leche vocabulary.)

### Teddy's answers

> English. MyRecipes-ready. No special preferences for this one.

### The skill's output

```markdown
# One-Pot Chicken and Rice

Weeknight chicken and rice cooked entirely in the Thermomix bowl. Smoky, savory, 30 minutes start to finish.

---

## General fields

| Field | Value |
|---|---|
| **Title** | One-Pot Chicken and Rice |
| **Description** | Weeknight chicken and rice cooked entirely in the Thermomix bowl. Smoky, savory, 30 minutes start to finish. |
| **Prep time** | 10 min |
| **Total time** | 35 min |
| **Portions** | 4 |
| **Difficulty** | Easy |

---

## Devices & Accessories
- Thermomix TM7
- Spatula

## Useful Items
- Cutting board
- Chef's knife
- Serving bowl

---

## Ingredients

1. 1 onion / chopped
2. 3 cloves garlic / minced
3. 30 g olive oil
4. 500 g boneless chicken thighs / cut into 2 cm chunks
5. 5 g smoked paprika
5. 3 g ground cumin
6. 1 red bell pepper / diced
7. 300 g long-grain rice
8. 600 g chicken stock
9. 5 g fine salt
10. 2 g black pepper
11. Fresh parsley / chopped, to garnish

---

## Preparation

### Step 1

🅰 **TYPE** this into "Describe step":
> Coloque la cebolla y el ajo en el vaso, pique **5 seg/vel 5**. Empuje hacia el fondo con la espátula.

🅱 **TAP the fan icon** → Manual tab → Time: **0** min **5** sec / Temperature: **OFF** / Speed: **5** → green check

🅲 **TAP the scale icon** → Linked tab → check **onion** + **garlic** → green check

✅ Tap green check to confirm. Tap "+" for the next step.

### Step 2

🅰 **TYPE** this into "Describe step":
> Add the olive oil. Sauté **3 min/120 °C/Vel 1** to soften the aromatics without browning.

🅱 **TAP the fan icon** → Manual tab → Time: **3** min **0** sec / Temperature: **120 °C** / Speed: **1** → green check

🅲 **TAP the scale icon** → Linked tab → check **olive oil** → green check

✅ Tap green check. Tap "+" for the next step.

### Step 3

🅰 **TYPE** this into "Describe step":
> Add the chicken thighs, smoked paprika, and cumin. Brown **5 min/Varoma/Vel 1** with reverse direction, MC off so steam can escape.

🅱 **TAP the fan icon** → Manual tab → Time: **5** min **0** sec / Temperature: **Varoma** / Speed: **soft-stir (reverse)** → green check

🅲 **TAP the scale icon** → Linked tab → check **chicken thighs** + **smoked paprika** + **ground cumin** → green check

✅ Tap green check. Tap "+" for the next step.

### Step 4

🅰 **TYPE** this into "Describe step":
> Add the bell pepper. Sauté **2 min/Varoma/Vel 1** reverse direction.

🅱 **TAP the fan icon** → Manual tab → Time: **2** min **0** sec / Temperature: **Varoma** / Speed: **soft-stir (reverse)** → green check

🅲 **TAP the scale icon** → Linked tab → check **red bell pepper** → green check

✅ Tap green check. Tap "+" for the next step.

### Step 5

🅰 **TYPE** this into "Describe step":
> Add the rice, chicken stock, salt, and pepper. Cook **18 min/100 °C/Vel 1** reverse direction, MC on.

🅱 **TAP the fan icon** → Manual tab → Time: **18** min **0** sec / Temperature: **100 °C** / Speed: **soft-stir (reverse)** → green check

🅲 **TAP the scale icon** → Linked tab → check **long-grain rice** + **chicken stock** + **fine salt** + **black pepper** → green check

✅ Tap green check. Tap "+" for the next step.

### Step 6

🅰 **TYPE** this into "Describe step":
> Let rest in the bowl 5 minutes with the lid closed. The residual heat finishes the rice.

🅱 SKIP (no Thermomix action)

🅲 SKIP (no ingredients added)

✅ Tap green check. Tap "+" for the next step.

### Step 7

🅰 **TYPE** this into "Describe step":
> Transfer to a serving bowl. Top with chopped parsley and serve.

🅱 SKIP (no Thermomix action)

🅲 **TAP the scale icon** → Linked tab → check **parsley** → green check

✅ Tap green check. Save the recipe.

---

## Tips

(Enter each line as a SEPARATE Tip in Cookidoo. Tap "+" between tips.)

- Boneless chicken thighs stay juicier than breast in a one-pot. If you only have breast, cut it bigger (3 cm chunks) and reduce the cooking time by 2 min.
- Long-grain rice only. Short-grain or arborio will go gummy. If using basmati, rinse it first and reduce stock to 550 g.
- The "rest 5 minutes with lid closed" step is non-negotiable. That's when the rice finishes absorbing the steam. Skip it and you get crunchy rice.
- For a deeper flavor, swap 100 g of the stock for 100 g dry white wine and add it after the chicken is browned.
- Leftover rice keeps 3 days in the fridge. Reheat with 2 tbsp water in a covered bowl for 90 sec.
```

### What this looks like when entered into Cookidoo

Top of recipe: title "One-Pot Chicken and Rice." Description pasted in. Prep time 10. Total time 35. Portions 4. Difficulty Easy. Devices: TM7, Spatula. Useful Items: cutting board, knife, serving bowl.

Ingredients: 11 rows, entered one at a time. Each row has quantity + unit + name in the main fields. Anything after `/` (like "chopped" or "cut into 2 cm chunks") goes in the small "preparation" field under each ingredient row.

Steps: 7 steps total, each entered using the 3-action flow.

- For Step 1: type "Coloque la cebolla y el ajo en el vaso, pique 5 seg/vel 5." Tap fan, set 0:05 / OFF / Vel 5, save. Tap scale, check onion + garlic, save.
- For Step 6 (the rest): type the prose, then SKIP the fan icon and SKIP the scale icon. Just tap the green check.
- For Step 7 (the garnish): type the prose, SKIP the fan icon, but tap the scale icon and link parsley.

Tips: 5 separate Tip entries, each added with the "+" button. NOT one big paragraph with dashes.

Total time spent typing into Cookidoo: about 4 minutes after the markdown is generated. Then save, walk over to the TM7, and start cooking.

---

## Anti-pattern: the wall-of-text trap

This is what NOT to do. In v0.1.0, the skill output looked like this per step:

```
**Step 1.** Coloque la cebolla, el ajo y el aceite en el vaso, pique 5 seg/vel 5, luego sofría 3 min/120°C/vel 1.
- *Vincular ingredientes:* cebolla, ajo, aceite de oliva
- *Manual:* 3:00 / 120 °C / Vel 1
```

A real user pasted that ENTIRE block into the "Describe step" field in Cookidoo, hit save, and moved on. The recipe ended up with:

- Step text rendered literally as: `**Step 1.** Coloque la cebolla, el ajo y el aceite en el vaso, pique 5 seg/vel 5, luego sofría 3 min/120°C/vel 1. - *Vincular ingredientes:* cebolla, ajo, aceite de oliva - *Manual:* 3:00 / 120 °C / Vel 1` — the asterisks bolded random fragments, the labels showed up as literal text, and the dashes appeared inline.
- No guided-cooking chip at the bottom of the step. The "3 min / 120 °C / Vel 1" was just bold text in the prose, not a setting. The TM7 didn't pre-load anything.
- No linked ingredients. The "*Vincular ingredientes:*" label was just text, not an instruction the user followed.
- Duplicate words like "vainillavainilla" or "cebollacebolla" because the prose mentioned the ingredient AND the linked-ingredient label also said it, and the user retyped one of them by accident.
- Tips entered as one giant paragraph: "- Boneless chicken thighs stay juicier - Long-grain rice only - The rest is non-negotiable" all on one line, with the dashes as plain text.
- Steps packed with too many actions: "Insert butterfly + add cream + add vanilla + whip + transfer + remove butterfly + rinse" all in one step, because the markdown encouraged it.

The v0.2.0 output prevents all of this by making the 3 actions explicit and refusing to put labels inside what you type. If you see a `*Vincular ingredientes:*` or `*Manual:*` in your final Cookidoo recipe, the user pasted the wrong thing.

---

## At-scale workflow: digitizing many recipes (the Moira use case)

Moira has a stack of family recipes she wants in Cookidoo. Some are cookbook photos, some are her mom's handwritten cards, some are Argentine TV recipes she Shazam'd off YouTube. Here's how to digitize all of them without losing your mind.

### Setup once

1. Pick a language. Spanish makes sense for Moira's family recipes. Stick with it.
2. Tell the skill the family preferences upfront: "Moira's family doesn't eat fish. Default to Argentine Spanish vocabulary (manteca not mantequilla, crema de leche not nata). Argentine flour 0000 is the default for baking. Dulce de leche brands in order of preference: La Salamandra, Havanna, Chimbote." The skill remembers and applies these automatically.
3. Make a folder on your Desktop or in the vault: `recipes-to-digitize/`. Drop all the photos and screenshots in there.

### Per-recipe loop

For each recipe in the folder:

1. Open a fresh Claude conversation (or keep one rolling — both work).
2. Attach the photo or paste the text. Say "convert this for Cookidoo."
3. The skill asks the 3 questions; after the first time, preferences are remembered.
4. Skill outputs the markdown with the 3-action format per step.
5. Sanity check it. Does the recipe match what's on the page? Did the skill miss a step? Did it convert units correctly?
6. Open Cookidoo. Enter fields top-to-bottom in the order from Step 5 above. For each preparation step, do the 3 actions (🅰 type, 🅱 fan icon, 🅲 scale icon).
7. Save. Move the photo from `recipes-to-digitize/` to `recipes-digitized/`.

A practiced operator can do 5-6 recipes an hour after the first one. The skill is fast; the bottleneck is typing into Cookidoo. The 3-action discipline adds maybe 10 seconds per step but saves you from re-doing the recipe later when you realize guided cooking is broken.

### Track progress with a checklist

For each recipe, track three states:

- **Converted:** the skill has produced markdown.
- **Entered:** the markdown is now in Cookidoo and saved.
- **Tested:** you've actually cooked it once and confirmed guided cooking works (chips appear, ingredients prompt at the right step).

A simple markdown checklist in `recipes-to-digitize/_progress.md`:

```
- [x] [x] [x] Mousse de Dulce de Leche
- [x] [x] [ ] Empanadas de Carne
- [x] [ ] [ ] Pollo a la Portuguesa
- [ ] [ ] [ ] Milanesas Napolitanas
- [ ] [ ] [ ] Pastafrola de Membrillo
```

Three checkboxes per recipe: converted, entered, tested. When all three are checked, the recipe is in your Cookidoo library and known to work.

### Memory makes batch work fast

Once you've told the skill your preferences, it remembers them across recipes. By recipe #4 or #5 you're not answering setup questions anymore. Just attach the photo, get back markdown, enter it.

If preferences change ("Moira's pregnant now, no raw eggs in mousse"), tell the skill. It updates and applies the new rule to future recipes.

---

## Troubleshooting

### Guided cooking shows plain text instead of a chip

This is the #1 issue. Symptom: you start cooking on the TM7, and instead of a nice chip that says "3 min / 120 °C / Vel 1" with a Start button, you see the plain text of your step description with no settings to confirm.

Cause: you forgot to tap the fan icon (🅱) for that step. The bold text inside the prose is just markdown bold, not a setting. Settings only get attached when you tap the fan icon and fill out the Manual tab.

Fix: open the recipe in the Cookidoo editor, find the broken step, tap the fan icon, enter the time/temperature/speed, save. The chip appears. Re-sync to the TM7.

### Step says "*Vincular ingredientes:*" or "*Manual:*" as literal text

You pasted the whole markdown block into the "Describe step" field. The skill's output uses those labels as display-only markers to tell you what 🅲 and 🅱 should be. They're never meant to be typed.

Fix: edit the step, delete those lines from the description text, then tap the scale icon and the fan icon to actually link ingredients and set Manual values. Save.

### Tips render as one paragraph with dashes

You pasted all the tips into the Tips field at once. Cookidoo's Tips field treats it as plain text, so the `-` characters stay as dashes inline.

Fix: delete that single Tip entry. Add each tip as a separate entry using the "+" button. One tip per entry.

### The recipe uses a technique the TM7 can't do

Classic example: a recipe calls for sabayon held at 60-70 °C in the jug while whisking. The TM7 MyRecipes editor only exposes 100 °C and up. The skill is calibrated to spot these and suggest a workaround.

Common patterns:

- **Low-temp sugar syrup or sabayon:** cook in a small saucepan off-Thermomix, use the Thermomix for whisking.
- **Tempered chocolate:** melt in a bowl over barely-simmering water (bain-marie), or microwave in 15-sec pulses.
- **Gentle warming of gelatin or honey:** microwave 10-15 seconds, not the Thermomix.
- **Hold at warm (40-50 °C):** the TM7 can't. Either work fast or use a thermal carafe.

The full list with examples is in `tm7-ui-constraints.md`. If the skill outputs a step that uses an "off-Thermomix" workaround, that's why.

### The recipe is in a language the skill wasn't asked about

Ask the skill to translate. "Translate this Italian recipe to Spanish first, then convert it." It'll do both passes in one go.

### Cookidoo MyRecipes form changes

Vorwerk updates the Cookidoo UI from time to time. If a field moves, if the fan icon becomes a different shape, if a new field appears (e.g., "allergens"), update `cookidoo-conventions.md` in the skill folder. The skill reads that file to know the form shape. Keep it in sync with what's actually in the UI.

### The step text feels wrong

Two common failure modes:

- **Quantities sneaked into the step text** ("Add 300 g cream"). They shouldn't be there. Quantities live in the linked ingredients (🅲) only. Ask the skill to clean it up.
- **Multiple machine actions in one step.** Wrong. Split into two steps. The skill usually catches this but sometimes a tightly-worded source recipe slips through.

### The skill produced something that doesn't sound like me

Ask it to rewrite in your voice. The skill respects the CLAUDE.md voice profile but recipe instructions are inherently formulaic (verb-led, imperative, no fluff). If the description or tips section feels stiff, ask for a rewrite. Don't fight with the step text — that's supposed to be formulaic.

---

## Tips for efficiency

- **Pick one language for your Cookidoo library and stick with it.** Mixing English and Spanish recipes makes search painful and looks messy. The skill will translate on request, but the choice is yours per library.
- **Always set Difficulty.** Cookidoo won't save without it, and it's what powers the difficulty filter when you're browsing later. Easy / Medium / Advanced — pick honestly. A risotto is Medium, not Easy.
- **Always fill in Useful Items.** Future-you on a Tuesday night won't remember that this recipe needs a fine-mesh sieve and a stand mixer. The TM7 reminds you upfront, which prevents the "I already started the recipe and now I realize I don't own a thermometer" panic.
- **Photograph the finished dish and upload it as the recipe image.** The visual is what helps you (and Moira, and visiting family) find the recipe in your library. A wall of text titles is hard to scan.
- **Test guided cooking before relying on it.** Cook the recipe once before assuming the conversion is perfect. If a step shows plain text instead of a chip, you know you forgot the fan icon on that one. Fix and re-save.
- **Add a "source" note as one of the tips.** "From Mom's recipe card, dated 1987" or "Adapted from Maru Botana cookbook page 142." Future you will want to know where this came from.
- **Build up a "house rules" memory.** Cream whipping defaults (1 min / Vel 3.5 / OFF with butterfly on TM7), preferred brands, dietary constraints, allergy notes. The skill carries these forward automatically once told. The more you give it, the less you re-type per recipe.
- **Bilingual households: keep one library per cook.** If Teddy cooks in English and Moira cooks in Spanish, two MyRecipes libraries (one per Cookidoo account, or one per "favorites" collection) is cleaner than mixing both languages in one place.

---

That's the whole v0.2.0 workflow. 5 minutes per recipe once you're warmed up, and the result is a TM7-guided cooking experience that actually shows guided cooking chips and prompts ingredients at the right step. Three actions per step. Type, fan, scale. Go digitize.
