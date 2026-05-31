# Sample workflow: from recipe photo to Cookidoo MyRecipes in 5 minutes

This is the end-to-end walkthrough for turning any recipe (cookbook page, blog URL, photo of grandma's index card, a text someone Slacked you) into a properly formatted Cookidoo MyRecipes entry that runs as guided cooking on your TM7.

If you've never used this skill, start here. If you've used it once and just need a reminder of the field mappings, jump to "Step 5: Copy fields to Cookidoo" below.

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
- "Turn this URL into Cookidoo format: https://example.com/chocolate-chip-cookies"
- "I want to digitize the chocolate chip cookies from the back of the Tollhouse bag. The recipe is: [describe]"

The skill auto-detects what you've given it (URL, photo, text, etc.) and starts a short conversation to gather the few things it can't infer.

### Step 2: Answer the 3 setup questions

The skill asks three things before generating output:

1. **Language?** English, Spanish, or "match the source." Pick one and stick with it across all your recipes. If you're bilingual like Teddy + Moira, decide upfront whether your Cookidoo library is in English or Spanish. Mixing is a headache later when you're searching.
2. **MyRecipes-ready output, or just a cooking guide?** "MyRecipes-ready" gives you the structured markdown with linked ingredients and Manual dropdown values, ready to paste into the Cookidoo form. "Cooking guide" gives you a casual recipe to read while you cook, no Cookidoo formatting. Default is MyRecipes-ready.
3. **Any preferences I should know about?** First time only. Things like: "we don't eat pork," "Moira hates cilantro," "always use La Salamandra dulce de leche if the recipe calls for it," "default cream whipping to 1 min / Vel 3.5 because Vel 4 over-whips on my machine." After you've told the skill once, it remembers.

### Step 3: Claude produces a markdown document

The skill returns a complete markdown file with these sections:

- Header (title + 1-2 sentence aspirational description)
- Campos generales / General fields table (prep time, total time, servings, difficulty)
- Devices & Accessories
- Useful Items (external bowls, thermometers, saucepans, etc.)
- Ingredientes / Ingredients (numbered list with prep notes)
- Preparación / Preparation (numbered verb-led steps with inline machine settings in bold)
- Tips (bulleted practical guidance)

You can read it back, sanity check it, ask for tweaks ("make step 4 less wordy" or "the description sounds too formal"), and iterate before you start copying to Cookidoo.

### Step 4: Open Cookidoo MyRecipes editor

Two options:

- **Browser:** Log into cookidoo.international (or your regional Cookidoo site), tap your profile, go to MyRecipes, hit "Create new recipe." Bigger screen, faster typing, recommended for batch work.
- **TM7 directly:** Open Cookidoo on the TM7, tap MyRecipes, "Create new." Useful if you want to test as you go, but slower because you're typing on a touch keyboard.

Either way, the recipe syncs across devices once saved. Start in the browser, finish on the TM7 if you want.

### Step 5: Copy fields from markdown to Cookidoo

This is the mechanical part. The markdown is laid out so each section maps 1:1 to a Cookidoo form field:

| Markdown section | Cookidoo field |
|---|---|
| Header (top of document) | Recipe title |
| "Descripción" / "Description" | Description text area |
| "Tiempo de preparación" | Preparation time |
| "Tiempo total" | Total time |
| "Porciones" | Number of servings |
| "Dificultad" | Difficulty (Easy / Medium / Advanced) |
| "Devices & Accessories" | Devices/Accessories checkboxes |
| "Useful Items" | Useful items (free text) |
| "Ingredientes" list | Ingredients panel (one row per item) |
| "Preparación" steps | Steps editor (one step at a time) |
| "Tips" | Tips section at bottom |

For each ingredient line in the markdown formatted as `[quantity] [unit] de [name] / [prep note]`, enter the quantity, unit, and name in the Cookidoo ingredient row, then put the prep note in the "preparation" field underneath.

### Step 6: For each step, set the Manual dropdown values

Each step in the markdown has a line that looks like:

```
*Manual:* 1:00 / OFF / Vel 3.5
```

That maps to the Manual dropdown at the bottom of the step editor: time = 1:00, temperature = OFF, speed = Vel 3.5. Cookidoo will automatically render this as a guided-cooking chip during cooking. The step text shouldn't repeat the numbers in prose; the chip handles that.

If the line says `*Manual:* ninguno` or `*Manual:* none`, skip the dropdown. That step has no machine action (it's a transfer step, a folding step, a wait step, etc.).

### Step 7: For each step, link the ingredients

Each step in the markdown also has a line:

```
*Vincular ingredientes:* crema de leche, extracto de vainilla
```

In the Cookidoo step editor, tap the scale icon and check off the ingredients listed. Now during guided cooking the TM7 will show "Add: 300 g crema de leche, 1 cdita extracto de vainilla" right at this step. This is the part most people skip and then regret when they're cooking and have no idea how much of what to add.

If the line says `*Vincular ingredientes:* ninguno`, skip. That step uses ingredients already in the bowl.

### Step 8: Save the recipe in Cookidoo

Hit Save. Cookidoo validates the recipe and syncs to your TM7 within a few seconds (assuming the TM7 is on WiFi). If validation fails, it's almost always because: (a) you forgot to set Difficulty, (b) you forgot to fill in a time field, or (c) one of your steps has a machine setting in the dropdown but no description in the step text. Fix and re-save.

### Step 9: Cook it

On the TM7, open Cookidoo, find your recipe under MyRecipes, tap it, hit "Start cooking." The TM7 walks you through each step with the linked ingredients and the machine settings pre-loaded. You just confirm and the machine does the rest.

First time you cook a converted recipe, expect 1-2 small tweaks. Maybe the speed is too high, maybe a step needs to be split. Go back to the Cookidoo editor and adjust. Recipes are living documents.

---

## Walkthrough with a real example: Chocolate Chip Cookies

Let's run the full workflow on a recipe that's deliberately NOT the dulce de leche mousse, so you can see how the skill behaves on something simpler.

### The input

Teddy types into Claude:

> Convert this for Cookidoo MyRecipes. From a cookbook page Moira has:
>
> Classic Chocolate Chip Cookies. Makes 24 cookies.
>
> 2 1/4 cups all-purpose flour
> 1 tsp baking soda
> 1 tsp salt
> 1 cup softened butter
> 3/4 cup granulated sugar
> 3/4 cup packed brown sugar
> 1 tsp vanilla extract
> 2 large eggs
> 2 cups chocolate chips
>
> Preheat oven to 375°F. Combine flour, baking soda, salt. In another bowl, beat butter, sugars, and vanilla until creamy. Add eggs one at a time. Gradually stir in flour mix. Stir in chocolate chips. Drop rounded tablespoons onto ungreased baking sheets. Bake 9-11 minutes. Cool on pans 2 minutes; transfer to wire racks.

### The skill's questions

**Claude:** Got it. Three quick questions before I convert:

1. Language: English or Spanish?
2. MyRecipes-ready output or a cooking guide to read?
3. Any preferences I should know? (Teddy's notes: cream whipping defaults to 1 min / Vel 3.5, Argentine Spanish vocabulary if Spanish, no preferences set yet for baking.)

### Teddy's answers

> English. MyRecipes-ready. For baking, default butter to unsalted, use grams not cups (Moira prefers metric), and add a note that Argentine all-purpose flour ("0000") works fine.

### The skill's output

```markdown
# Classic Chocolate Chip Cookies

Soft-center, crisp-edge chocolate chip cookies. Makes 24. The Thermomix handles the creaming and mixing; the oven does the rest.

---

## General fields

| Field | Value |
|---|---|
| **Title** | Classic Chocolate Chip Cookies |
| **Description** | Soft-center, crisp-edge chocolate chip cookies. The Thermomix creams the butter and sugars in seconds and mixes the dough without overworking it. |
| **Prep time** | 15 min |
| **Total time** | 35 min |
| **Servings** | 24 cookies |
| **Difficulty** | Easy |

---

## Devices & Accessories
- Thermomix TM7
- Spatula

## Useful Items
- 2 baking sheets
- Parchment paper
- Small bowl (for flour mix)
- Wire cooling rack
- Tablespoon or small cookie scoop

---

## Ingredients

1. 280 g all-purpose flour (0000 works)
2. 5 g baking soda
3. 5 g fine salt
4. 225 g unsalted butter / softened, room temperature
5. 150 g granulated sugar
6. 165 g brown sugar / packed
7. 1 tsp vanilla extract
8. 2 large eggs / room temperature
9. 340 g chocolate chips

---

## Preparation

**Step 1.** Preheat the oven to **190 °C** (375 °F). Line 2 baking sheets with parchment paper.
- *Link ingredients:* none
- *Manual:* none

**Step 2.** Place the flour, baking soda, and salt in a small bowl. Whisk to combine. Reserve.
- *Link ingredients:* all-purpose flour, baking soda, fine salt
- *Manual:* none

**Step 3.** Place the butter, granulated sugar, brown sugar, and vanilla in the mixing bowl. Cream **30 sec/speed 4**.
- *Link ingredients:* unsalted butter, granulated sugar, brown sugar, vanilla extract
- *Manual:* 0:30 / OFF / Vel 4

**Step 4.** Scrape the sides, add the eggs, mix **20 sec/speed 4** until combined.
- *Link ingredients:* eggs
- *Manual:* 0:20 / OFF / Vel 4

**Step 5.** Add the reserved flour mixture. Mix **30 sec/speed 3** until just combined. Do not overmix.
- *Link ingredients:* none
- *Manual:* 0:30 / OFF / Vel 3

**Step 6.** Add the chocolate chips. Mix **15 sec/slow-stir** with reverse direction.
- *Link ingredients:* chocolate chips
- *Manual:* 0:15 / OFF / soft-stir

**Step 7.** Drop rounded tablespoons of dough (about 30 g each) onto the prepared sheets, leaving 5 cm between cookies.
- *Link ingredients:* none
- *Manual:* none

**Step 8.** Bake **10 min** until edges are golden and centers still look slightly underdone.
- *Link ingredients:* none
- *Manual:* none

**Step 9.** Cool on the pans for 2 minutes. Transfer to a wire rack to finish cooling.
- *Link ingredients:* none
- *Manual:* none

---

## Tips

- Butter must be properly softened, not melted. Press with a finger and it should give but hold its shape. If it's too cold, the creaming step won't aerate; too warm and the cookies spread too much.
- Brown sugar should be packed when you measure. The 165 g already accounts for packing.
- For chewier cookies, swap 50 g of granulated sugar for an extra 50 g brown sugar. More moisture, softer center.
- For thicker cookies, chill the shaped dough balls on the sheets for 30 min before baking.
- Argentine 0000 flour works as a 1:1 substitute. If using harina leudante, omit the baking soda and salt.
- Chocolate chips: semi-sweet is classic. Try chopping a 70% dark chocolate bar instead for a less-sweet, more adult version.
- These freeze well as dough balls. Freeze on a sheet, then bag. Bake from frozen, add 2 min to bake time.
```

### Side-by-side mapping for the cookies recipe

| Markdown section | Where it goes in Cookidoo |
|---|---|
| `# Classic Chocolate Chip Cookies` | Title field |
| Description in the table | Description text area |
| Prep time: 15 min | Prep time field |
| Total time: 35 min | Total time field |
| Servings: 24 cookies | Servings field |
| Difficulty: Easy | Difficulty dropdown |
| Devices & Accessories list | Devices/Accessories checkboxes |
| Useful Items list | Useful items text field |
| Ingredient lines 1-9 | 9 rows in the ingredient panel |
| Step 1 (preheat oven) | Step 1, no Manual settings |
| Step 3 (cream butter + sugars) | Step 3, Manual = 0:30 / OFF / Vel 4, link butter + sugars + vanilla |
| Step 6 (chocolate chips, slow stir) | Step 6, Manual = 0:15 / OFF / soft-stir icon, link chocolate chips |
| Tips bullets | Tips section at bottom |

Total time spent: probably 4 minutes to type into Cookidoo, including linking ingredients to each step. Then save, walk over to the TM7, and start cooking.

---

## At-scale workflow: digitizing many recipes (the Moira use case)

Moira has a stack of family recipes she wants in Cookidoo. Some are cookbook photos, some are her mom's handwritten cards, some are Argentine TV recipes she Shazam'd off YouTube. Here's how to digitize all of them without losing your mind.

### Setup once

1. Pick a language. Spanish makes sense for Moira's family recipes. Stick with it.
2. Tell the skill the family preferences upfront: "Moira's family doesn't eat fish. Default to Argentine Spanish vocabulary (manteca not mantequilla, crema de leche not nata). Argentine flour 0000 is the default for baking. Dulce de leche brands in order of preference: La Salamandra, Havanna, Chimbote." The skill will remember and apply these automatically.
3. Make a folder on your Desktop or in the vault: `recipes-to-digitize/`. Drop all the photos and screenshots in there.

### Per-recipe loop

For each recipe in the folder:

1. Open a fresh Claude conversation (or use a single ongoing one — the skill is fine either way).
2. Attach the photo or paste the text. Say "convert this for Cookidoo."
3. The skill asks the 3 questions; first time you set preferences, subsequent times it just confirms.
4. Skill outputs the markdown.
5. Sanity check it. Does the recipe match what's on the page? Did the skill miss a step? Did it convert units correctly?
6. Open Cookidoo. Paste field by field. Save.
7. Move the photo from `recipes-to-digitize/` to `recipes-digitized/`.

A practiced operator can do 5-6 recipes an hour after the first one. The skill is fast; the bottleneck is typing into Cookidoo.

### Track progress with a checklist

For each recipe, you want to know three states:

- **Converted:** the skill has produced markdown.
- **Entered:** the markdown is now in Cookidoo and saved.
- **Tested:** you've actually cooked it once and confirmed it works.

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

Once you've told the skill your preferences, it remembers them across recipes. By recipe #4 or #5 you're not answering setup questions anymore. You're just attaching the photo and getting back markdown.

If preferences change ("Moira's pregnant now, no raw eggs in mousse"), tell the skill. It updates and applies the new rule to future recipes.

---

## Troubleshooting

### The recipe uses a technique the TM7 can't do

Classic example: a recipe calls for sabayon held at 60-70 °C in the jug while whisking. The TM7 MyRecipes editor only exposes 100 °C and up. The skill is calibrated to spot these and suggest a workaround.

Common patterns and workarounds:

- **Low-temp sugar syrup or sabayon:** cook in a small saucepan off-Thermomix, use the Thermomix for whisking. See the mousse de dulce de leche example.
- **Tempered chocolate:** melt in a bowl over barely-simmering water (bain-marie), or microwave in 15-sec pulses.
- **Gentle warming of gelatin or honey:** microwave 10-15 seconds, not the Thermomix.
- **Hold at warm (40-50 °C):** the TM7 can't. Either work fast or use a thermal carafe.

The full list with examples is in `tm7-ui-constraints.md`. If the skill outputs a step that uses an "off-Thermomix" workaround, that's why.

### The recipe is in a language the skill wasn't asked about

Ask the skill to translate. "Translate this Italian recipe to Spanish first, then convert it." It'll do both passes in one go.

### Cookidoo MyRecipes form changes

Vorwerk updates the Cookidoo UI from time to time. If a field moves, if the Manual dropdown changes, if a new field appears (e.g., "allergens"), update `cookidoo-conventions.md` in the skill folder. The skill reads that file to know the form shape. Keep it in sync with what's actually in the UI.

### The step text feels wrong

Two common failure modes:

- **Quantities sneaked into the step text** ("Add 300 g cream"). They shouldn't be there. Quantities live in the linked ingredients panel only. Ask the skill to clean it up.
- **Multiple machine actions in one step.** Wrong. Split into two steps. The skill usually catches this but sometimes a tightly-worded source recipe slips through.

### The skill produced something that doesn't sound like me

Ask it to rewrite in your voice. The skill respects the CLAUDE.md voice profile but recipe instructions are inherently formulaic (verb-led, imperative, no fluff). If the description or tips section feels stiff, ask for a rewrite. Don't fight with the step text — that's supposed to be formulaic.

---

## Tips for efficiency

- **Pick one language for your Cookidoo library and stick with it.** Mixing English and Spanish recipes makes search painful and looks messy. The skill will translate on request, but the choice is yours per library.
- **Always set Difficulty.** Cookidoo won't save without it, and it's what powers the difficulty filter when you're browsing later. Easy / Medium / Advanced — pick honestly. A risotto is Medium, not Easy.
- **Always fill in Useful Items.** Future-you on a Tuesday night will not remember that this recipe needs a fine-mesh sieve and a stand mixer. The TM7 reminds you upfront, which prevents the "I already started the recipe and now I realize I don't own a thermometer" panic.
- **Photograph the finished dish and upload it as the recipe image.** The visual is what helps you (and Moira, and visiting family) find the recipe in your library. A wall of text titles is hard to scan.
- **Test before relying on it.** Cook the recipe once before assuming the conversion is perfect. Adjust speeds, times, or step order based on what you actually saw. Save the adjustments.
- **Add a "source" note in the tips section.** "From Mom's recipe card, dated 1987" or "Adapted from Maru Botana cookbook page 142." Future you will want to know where this came from.
- **Build up a "house rules" memory.** Cream whipping defaults, preferred brands, dietary constraints, allergy notes. The skill carries these forward automatically once told. The more you give it, the less you re-type per recipe.
- **Bilingual households: keep one library per cook.** If Teddy cooks in English and Moira cooks in Spanish, two MyRecipes libraries (one per Cookidoo account, or one per "favorites" collection) is cleaner than mixing both languages in one place.

---

That's the whole workflow. 5 minutes per recipe once you're warmed up, and the result is a TM7-guided cooking experience that walks you through the dish step by step. Go digitize.
