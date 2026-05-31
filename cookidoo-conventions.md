# Cookidoo Recipe Conventions

This is the canonical reference for how Vorwerk writes recipes in Cookidoo. If you're authoring a recipe for the `cookidoo-recipe-builder` skill, every output should match these patterns.

## Why these conventions exist

Cookidoo guided cooking on the TM7 reads each step out loud and renders machine settings as tappable chips. That experience only works when:

1. The cook can hear and act on a step in 5-10 seconds. Long steps stall the flow.
2. Verbs come first so the cook knows what to do before any context.
3. Quantities live in the ingredient panel (the scale icon), not in step text, so the panel can drive shopping lists, scaling, and substitutions.
4. Machine settings appear inline in a predictable format so the parser can extract them into chips.

A wall-of-text custom recipe technically works in MyRecipes, but it breaks the guided flow. The cook ends up reading instead of cooking. These conventions are reverse-engineered from Vorwerk's official "Tinga de pollo" recipe and a half-dozen others. Treat them as non-negotiable.

---

## The 8 patterns

### 1. Each step starts with an imperative verb

The first word is always a command. No "First, you'll want to..." No "Now we..." Just the verb.

**Spanish verbs in the Vorwerk register:**
Coloque, Añada, Pique, Bata, Transfiera, Reserve, Lave, Sirva, Cocine, Sofría, Sazone, Decore, Mezcle, Hierva, Deshebre, Tueste, Hornee, Hidrate, Enfríe, Cubra, Vierta, Retire, Incorpore, Vuelque, Espolvoree, Forme, Estire, Ablande, Reparta, Refrigere, Congele, Caliente, Funda, Monte, Drene.

**English verbs in the Vorwerk register:**
Place, Add, Chop, Whip, Transfer, Reserve, Wash, Serve, Cook, Sauté, Season, Decorate, Mix, Boil, Shred, Toast, Bake, Hydrate, Chill, Cover, Pour, Remove, Incorporate, Return, Sprinkle, Form, Roll, Soften, Distribute, Refrigerate, Freeze, Heat, Melt, Mount, Drain, Garnish.

**Do this:**

```
Coloque los jitomates, la cebolla y el ajo en el vaso, pique 4 seg/vel 5.
```

```
Add the chipotles and adobo sauce to the mixing bowl, blend 30 sec/speed 7.
```

**Not this:**

```
Now you'll want to chop up the tomatoes, onion, and garlic together in the bowl.
```

```
The next thing to do is combine the chipotles with their adobo sauce and blend them.
```

The "you'll want to" / "the next thing" patterns are conversational fillers. Cookidoo's text-to-speech reads them as wasted seconds.

---

### 2. Steps are 1-2 sentences max

One step covers one action or one tightly-coupled pair (e.g., process + transfer to reserve). If you need 3 sentences, you probably need 2 steps.

**Do this:**

```
Coloque la crema en el vaso con la mariposa, bata 1 min/vel 3.5/sin temperatura.
Transfiera a un bol y reserve en el refrigerador.
```

This is one step with two sentences. The second sentence is a quick "what to do with the result" — it stays attached because separating it would interrupt the cook mid-action.

**Not this:**

```
Take the cream out of the refrigerator. Make sure it's very cold. Pour it into the mixing bowl carefully. Attach the butterfly whisk. Set the speed to 3.5 and the time to 1 minute. Watch through the lid the whole time so you don't over-whip. When you see soft peaks forming, stop the machine. Transfer the whipped cream to a bowl and put it back in the refrigerator.
```

Eight sentences of one action. The cook can't process this audibly. Break it into 1-2 steps, push coaching ("watch through the lid") into the Tips section.

---

### 3. Machine settings appear INLINE in bold, with strict format

The format is `[number] [unit]/[parameter]/[parameter]`. Always bold. Always inline in the sentence.

**The format examples:**

- `**4 seg/vel 5**` — 4 seconds at speed 5
- `**15 min/Varoma/vel 1**` — 15 minutes at Varoma temperature, speed 1
- `**1 min/vel 3.5**` — 1 minute at speed 3.5, no temperature
- `**3 min/100°C/vel 2**` — 3 minutes at 100°C, speed 2
- `**8 seg/vel 4**` — 8 seconds at speed 4

**Do this:**

```
Coloque los jitomates, la cebolla y el ajo en el vaso, pique **4 seg/vel 5**.
```

```
Sofría las verduras **6 min/Varoma/vel 1**.
```

**Not this:**

```
Coloque los jitomates en el vaso. Pique durante 4 segundos a velocidad 5.
```

```
Sauté the vegetables for 6 minutes at Varoma temperature and speed 1.
```

The prose version doesn't render as a chip. The cook has to read the sentence and translate it into machine settings themselves. The bold inline format gets parsed automatically.

**One more thing:** when you set the settings in the MyRecipes Manual dropdown, Cookidoo renders the chip during guided cooking. **Don't repeat the settings in prose after the chip.** So this is wrong:

```
Pique **4 seg/vel 5** durante 4 segundos a velocidad 5.
```

Just the bold inline version is enough.

**Speed label format:**

- **Spanish step text:** `vel` lowercase, e.g., `**1 min/vel 3.5**`
- **English step text:** `speed` lowercase, e.g., `**1 min/speed 3.5**`
- **Manual dropdown lines (the "Manual:" sub-line under each step):** `Vel` capitalized in both languages, mirroring the Cookidoo UI label

Never use abbreviations like `sp` for speed. Always full word.

---

### 4. Quantities NEVER appear in step text

Quantities live in the ingredient panel (the scale icon in MyRecipes). The cook taps the scale icon to see the linked ingredient with its weight. Step text references the ingredient by name only.

**Do this:**

```
Coloque la crema en el vaso con la mariposa, bata **1 min/vel 3.5**.
```

```
Add the chicken to the simmering sauce and shred with two forks.
```

```
Transfiera el pollo deshebrado al vaso, mezcle con la salsa **30 seg/vel 1**.
```

Notice how the step calls the ingredient by name: "la crema", "el pollo deshebrado", "la salsa", "the chicken". Never "300 g of cream" or "the 500g of cooked chicken".

**Not this:**

```
Agregar 300 g de crema al vaso con la mariposa.
```

```
Add 500g of cooked shredded chicken to the 600ml of simmering sauce.
```

Why this matters: when a user scales the recipe from 4 servings to 6, Cookidoo updates the ingredient panel automatically. If you've hard-coded "300 g" into step text, the step text now lies. The ingredient panel says 450g and the step still says 300g. Total confusion.

The same logic applies to fractions, cups, tablespoons, anything quantitative. Reference by name. Let the panel do the math.

**Edge case:** descriptors like "half" or "a handful" are also wrong. If a step needs half the cream, the recipe should list "cream — first half" and "cream — second half" as two separate ingredient lines, each linked from its own step.

---

### 5. One machine setting per step (or zero)

A step can have at most one chip. If a recipe needs two different machine actions, that's two steps.

**Do this (two steps):**

```
Coloque las yemas y el azúcar en el vaso con la mariposa, bata **5 min/vel 4**.

Añada el almíbar caliente lentamente por el bocal mientras bate **6 min/vel 4**.
```

**Not this (one step trying to do two things):**

```
Whip the yolks with sugar 5 min/speed 4, then while still whipping, slowly pour the hot syrup through the lid hole and continue another 6 min/speed 4.
```

The machine can't run two different timer/speed combos in one step. Even if the actions are logically connected, the UI requires two separate steps with two chips.

**Zero-chip steps are fine.** Prep actions, transfers, and rest periods don't need machine settings:

```
Transfiera la mezcla a un bol y reserve en el refrigerador 30 min.
```

This step has no chip — there's no machine action — but the resting time is part of the recipe and belongs as its own step so the guided flow pauses there.

**Multiple non-machine actions can chain in one step.** A prep step like "wash, dry, and chop the cilantro" doesn't trigger the machine, so it can stay in one step even though it's three actions.

---

### 6. Ingredient list format

The pattern: `[quantity] [unit] de [name]` with an optional preparation note on a second line, separated by `/`.

**Spanish examples:**

```
250 g de jitomate guaje / en cuartos
300 g de crema de leche 35% / muy fría
500 g de pollo cocido / deshebrado
2 chiles chipotles en adobo / sin semillas
50 g de cebolla blanca / en trozos
3 dientes de ajo / pelados
```

**English examples:**

```
250 g Roma tomatoes / quartered
300 g heavy cream 35% / very cold
500 g cooked chicken / shredded
2 chipotles in adobo / seeded
50 g white onion / roughly chopped
3 garlic cloves / peeled
```

The prep note describes what state the ingredient should be in *before* the step that uses it. "Very cold" tells the cook to refrigerate the cream ahead of time. "Quartered" tells them to cut the tomatoes before placing them in the jug.

**Do this:**

```
300 g de crema de leche 35% / muy fría
```

The cook reads "very cold" and pulls the cream from the fridge right before whipping.

**Not this:**

```
300 g de crema de leche, asegúrate de que esté bien fría antes de batir
```

The prep instruction is buried in prose. The MyRecipes panel doesn't display it cleanly. And it ends up duplicated in the step text, which is wrong (see pattern 4).

---

### 7. Description: short and aspirational, 1-2 sentences

The description sells the dish. It tells the user why they want to make this, not how it's made.

**Do this:**

```
Mousse suave y aireada de dulce de leche argentino, montada con la técnica francesa de pâte à bombe. Sin gelatina. Perfecta para servir en copas.
```

```
Smoky, tangy shredded chicken in chipotle-tomato sauce. The classic Mexico City taco filling, ready in 30 minutes on the Thermomix.
```

Both are 1-2 sentences. Both name the technique or origin briefly. Both end with a hook ("perfect for serving in glasses", "ready in 30 minutes").

**Not this:**

```
This is a delicious Argentine-style mousse made with dulce de leche. The technique we use is called pâte à bombe, which is a French method where you cook a sugar syrup and stream it into whipped egg yolks while continuing to whip them. This creates a stable foam that doesn't need gelatin. The cream is then folded in gently to lighten the mixture. We recommend chilling for at least 4 hours before serving so the mousse sets up properly. This recipe makes 6 servings.
```

That's an essay. It explains technique (belongs in tips), gives chilling instructions (belongs in steps), and tells the user the yield (already in the metadata). The user opens the description to decide if they want to make this dish, not to read a textbook.

---

### 8. Tips section: bulleted, practical guidance

Tips are where the coaching lives. Brand recommendations, substitutions, things to watch for, variations, why something might go wrong.

**Do this:**

```
**Tips:**

- Use Argentine dulce de leche — La Salamandra, Havanna, or Chimbote. Mexican cajeta is too thin and won't set.
- The cream must be cold (under 5°C) before whipping. Warm cream won't form peaks.
- Watch through the lid when whipping cream and stop at soft peaks. Over-whipped cream turns grainy and won't fold cleanly.
- Sugar syrup target: 118°C (firm-ball stage). A candy thermometer is the only way to know.
- For a chocolate variant: fold in 50g of melted dark chocolate at the end.
- Chill at least 4 hours, ideally overnight.
```

Each bullet is a single piece of guidance the cook actually needs. Brand names, temperatures, substitutions, variations.

**Not this:**

```
**Tips:**

- This is a really nice recipe.
- Make sure you follow the steps carefully.
- Have fun!
```

Empty tips waste the section. If you don't have practical guidance, leave the section out.

**What moves from steps to tips:**

If a step would otherwise say "watch through the lid and stop at soft peaks because if you over-whip the cream it will get grainy and won't fold properly", that's three different concerns:

1. The action ("whip") — stays in the step
2. The warning ("watch and stop") — moves to tips
3. The explanation ("why over-whipping is bad") — moves to tips

The step becomes: `Coloque la crema en el vaso con la mariposa, bata **1 min/vel 3.5**.`

The tip becomes: `Watch through the lid and stop at soft peaks. Over-whipped cream is grainy and won't fold cleanly.`

---

## TM7 MyRecipes UI constraints

Beyond the writing patterns, the TM7 editor has hard limits that change what recipes are possible to digitize:

### Temperature picker is discrete

Available temperatures: OFF, 100°C, 105°C, 110°C, 120°C, 130°C, 140°C, 150°C, 160°C, 170°C, 175°C, 185°C, 195°C, 200°C, 205°C, 212°C, 220°C.

**Notably missing:** 37°C, 40°C, 50°C, 60°C, 70°C, 80°C, 90°C. There's no way to set a sub-100°C temperature in MyRecipes.

**What this rules out:**
- Classical sabayon technique (egg yolks at ~70°C)
- Tempering chocolate inside the jug
- Yogurt incubation
- Sous-vide-style holds
- Melting butter without browning it
- Hydrating gelatin in warm liquid (without going over 100°C)

**Workarounds:**
- Cook sugar syrups in a saucepan off-Thermomix, then stream them in (see the Mousse de Dulce de Leche example)
- Use room-temperature ingredients where possible
- Use the microwave for tiny warming tasks (10-15 seconds for gelatin)
- Use the Varoma for steaming if the dish tolerates ~100°C

### No butterfly toggle in the editor

Butterfly is a physical attachment, not a software setting. Describe it in step text: "Coloque la mariposa en las cuchillas, bata..."

The TM7 enforces max speed 4 when butterfly is mounted. Don't set speed 5+ in any step where the butterfly should be in place — the machine will refuse to run.

### No reverse direction toggle in the editor

Same as butterfly — describe it in step text if needed: "Cocine en sentido inverso 5 min/100°C/vel 1." (Spanish) or "Cook in reverse direction 5 min/100°C/speed 1." (English).

### Modes tab options

The Modes tab in the step editor offers: Dough, Browning, Turbo, Steaming, Blend, Warm Up, Rice Cooker.

These are alternatives to setting raw time/temp/speed. Use them when the recipe calls for a Mode by name (e.g., "Kneading the dough on Dough mode").

### Speed picker

Range: 0.5 to 10, plus a slow-stir/soft icon (used for delicate folding-style mixing).

---

## Polished Vorwerk recipe vs beginner's wall-of-text

Here's the same recipe written two ways. Both are technically valid in MyRecipes. Only one works in guided cooking.

### Beginner's wall-of-text (don't do this)

```
Step 1: First, get your tomatoes ready. You'll need about 250 grams. Cut them into quarters so they fit in the jug easily. Then peel the onion and cut it into chunks. Also peel 3 garlic cloves. Put everything together in the Thermomix jug. Now set the timer for 4 seconds and the speed to 5, and press start. When it's done, scrape down the sides and check that everything is chopped finely. If it's not chopped enough, run it again for another 2-3 seconds.

Step 2: Now you need to cook the mixture down. Set the temperature to 100°C, the time to 15 minutes, and the speed to 1. Press start. While it's cooking, get your chicken ready. You should have 500 grams of cooked chicken from before. Shred it with two forks if you haven't already. After the timer goes off, the tomato mixture should be reduced and saucy.

Step 3: Add the shredded chicken to the jug along with the chipotles in adobo (2 of them, with the sauce). Mix on reverse for 5 minutes at 100°C and speed 1. Be careful not to over-mix because you want the chicken to stay in shreds.
```

What's wrong:
- Steps are 5+ sentences each
- Quantities appear in step text ("250 grams", "500 grams", "2 of them")
- Machine settings appear in prose, not bold inline
- Coaching ("be careful not to over-mix") is in the step instead of tips
- Conversational fillers ("Now you need to", "First, get your")
- Optional re-run instructions ("If it's not chopped enough, run it again") confuse the guided flow

### Polished Vorwerk style (do this)

```
**Ingredients:**

250 g de jitomate guaje / en cuartos
50 g de cebolla blanca / en trozos
3 dientes de ajo / pelados
500 g de pollo cocido / deshebrado
2 chiles chipotles en adobo

**Steps:**

1. Coloque los jitomates, la cebolla y el ajo en el vaso, pique **4 seg/vel 5**.

2. Cocine la salsa **15 min/100°C/vel 1**.

3. Añada el pollo deshebrado y los chipotles, mezcle en sentido inverso **5 min/100°C/vel 1**.

**Tips:**

- Si la salsa queda muy líquida, cocine 3 minutos extra sin tapa.
- Mezcle suavemente en el paso 3 para que el pollo conserve sus hebras.
- Para una versión más picante, añada un chipotle extra o un poco más de adobo.
```

What's right:
- Each step starts with a verb (Coloque, Cocine, Añada)
- Each step is 1 sentence
- Settings appear inline in bold with the strict format
- No quantities in step text — they live in the ingredient panel
- One machine setting per step
- Coaching ("mezcle suavemente para conservar hebras") moved to tips
- Tips section has practical, specific guidance

---

## Author checklist

Before you save a recipe to MyRecipes, run it through this checklist:

### Description
- [ ] 1-2 sentences max
- [ ] Sells the dish (why I'd want to make this)
- [ ] No technique explanations (those go in tips)
- [ ] No yield/serving info (that's in metadata)

### Ingredients
- [ ] Format: `[quantity] [unit] de [name]` (Spanish) or `[quantity] [unit] [name]` (English)
- [ ] Prep notes on a second line separated by `/` (e.g., `/ en cuartos`, `/ very cold`)
- [ ] No instructions in the ingredient line ("make sure it's...") — those go in tips
- [ ] All ingredients used in at least one step
- [ ] If a single ingredient is used in two steps with different amounts, split it into two lines

### Steps
- [ ] Every step starts with an imperative verb
- [ ] Every step is 1-2 sentences (rarely 3 if there's a clear reason)
- [ ] No quantities anywhere in step text
- [ ] Machine settings appear inline in bold with format `**[number] [unit]/[parameter]/[parameter]**`
- [ ] Settings format uses `seg` (Spanish) or `sec` (English), `min`, `vel`/`speed`, °C, Varoma
- [ ] One machine setting per step (or zero)
- [ ] No conversational fillers ("First, you'll want to...", "Now we...")
- [ ] No coaching/warnings in steps (moved to tips)
- [ ] Butterfly attachment described in step text, not in a toggle
- [ ] Reverse direction described in step text, not in a toggle
- [ ] Sub-100°C techniques handled with off-Thermomix workarounds
- [ ] Step text references ingredients by name only ("la crema", not "300 g de crema")

### Tips
- [ ] Bulleted list, not paragraphs
- [ ] Each tip is specific and practical (brand, temperature, substitution, variation, warning)
- [ ] No filler tips ("have fun!", "follow the steps carefully")
- [ ] Coaching that was removed from steps lives here

### Language consistency
- [ ] If Spanish: Argentine vocabulary where the user is Argentine ("manteca", "crema de leche", "dulce de leche")
- [ ] If English: TM7 vocabulary ("mixing bowl" not "jug", "speed" not "vel", "sec" not "seg")
- [ ] Verb register matches the language (imperative formal "Coloque" vs casual "Place")

### TM7 UI compatibility
- [ ] All temperatures are in the available set (OFF, 100-220°C in discrete steps)
- [ ] All speeds are 0.5-10 or the slow-stir icon
- [ ] No step requires speed 5+ with butterfly mounted

### The "would I want to follow this in guided mode" test
- [ ] Can I picture the TM7 reading each step out loud and the cook following along without re-reading?
- [ ] Does each chip make sense on its own when it pops up?
- [ ] Would a stranger making this for the first time get tripped up anywhere?

If any box is unchecked, fix it before saving.

---

## Reference: the canonical example

The Mousse de Dulce de Leche (Pâte à Bombe) recipe at `/Users/teddyfay/Desktop/Teddy Vault/991- outputs/2026.05.30.mousse-dulce-de-leche-pate-a-bombe.md` demonstrates all 8 patterns plus the sub-100°C workaround. Read it whenever you need a reference for the right shape.

Key features it demonstrates:
- Sugar syrup cooked off-Thermomix in a saucepan (because TM7 MyRecipes can't do <100°C reliably for sabayon-style techniques)
- Useful Items field listing external tools (saucepan, candy thermometer, bowls)
- Verb-led steps with inline bold settings
- Cream whipping at **1 min/vel 3.5** with butterfly, watching through the lid (user-specific calibration after discovering vel 4 / 2 min over-whips 300g of cream to grainy)
- No-gelatin variant using whole eggs + yolks for structure
- Tips section that captures all the "watch out for this" coaching that doesn't belong in steps
