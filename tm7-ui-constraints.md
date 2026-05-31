# TM7 MyRecipes editor — UI constraints reference

## What this document is

Cookidoo MyRecipes is Vorwerk's recipe builder for the Thermomix TM7. It's where you input custom recipes that then render as guided-cooking flows on the machine itself. The editor exposes a constrained set of UI controls — temperature picker, speed picker, time picker, modes — and those controls dictate what a recipe author can actually express.

This matters because **several classical cooking techniques cannot be expressed inside the TM7 jug** through MyRecipes. The editor doesn't expose the full range the hardware can technically achieve, and even where it does, some techniques require temperatures below the picker's minimum.

If you're authoring a recipe and the technique calls for something the editor can't represent, you have two options: redesign the step to work within the constraints, or move that step outside the Thermomix (saucepan, microwave, bain-marie, room temp). This document catalogs the constraints and the workarounds.

---

## Temperature picker

The temperature picker in the MyRecipes editor offers these values, in this order:

- **OFF** (no heat)
- **100°C**
- **105°C**
- **110°C**
- **120°C**
- **130°C**
- **140°C**
- **150°C**
- **160°C**
- **170°C**
- **175°C**
- **185°C**
- **195°C**
- **200°C**
- **205°C**
- **212°C**
- **220°C**

Plus **Varoma** (steam mode, separate selection) and **100°C** as the boiling-water default.

### What's missing

Low temperatures — anything from roughly 37°C to 95°C — are not available in the MyRecipes editor. There is no 37°C, no 50°C, no 60°C, no 70°C, no 80°C, no 90°C. The picker jumps straight from OFF to 100°C.

### Implications

This blocks a whole category of classical techniques that depend on precise low-heat cooking:

- **Sabayon / pâte à bombe / zabaglione:** these require holding yolks + sugar syrup at ~70-85°C while whipping. Not possible inside the jug via MyRecipes.
- **Crème anglaise / custard bases:** thicken at 82-85°C. Below the picker minimum.
- **Tempered eggs / lemon curd:** same problem.
- **Melting chocolate:** dark chocolate melts at 45-50°C, milk chocolate at 40-45°C. The TM7 can technically do this in Warm Up mode, but the editor doesn't expose those exact temps.
- **Proofing yeast doughs:** wants 27-32°C. Not available.
- **Tempering chocolate:** requires 31-32°C with precise control. Out of reach entirely.
- **Sous vide-style cooking:** any low-temp protein cookery — out.
- **Yogurt-making:** needs 40-45°C hold. Out.
- **Honey-warming / butter-softening:** anything that just wants gentle warmth.

If your source recipe calls for any of these, you need a workaround. See the catalog below.

---

## Speed picker

The speed picker offers:

- **Soft / slow-stir icon** (the gentle stirring symbol, used for keeping ingredients moving without breaking them up — typically pairs with cooking modes)
- **0.5**
- **1**
- **1.5**
- **2**
- **2.5**
- **3**
- **3.5**
- **4**
- **4.5**
- **5**
- **5.5**
- **6**
- **6.5**
- **7**
- **7.5**
- **8**
- **8.5**
- **9**
- **9.5**
- **10**

Speed in Cookidoo step text renders as "vel 5", "vel 3.5", etc. Always written as the number, not the word "speed."

### Notes

- **Butterfly enforces max speed 4.** When the physical butterfly attachment is mounted, the machine refuses speeds above 4. The editor doesn't enforce this — it's a runtime hardware limit. If your step text says "Coloque la mariposa" and the inline setting is "vel 5", the recipe will fail on the machine. Author defensively: butterfly steps always cap at vel 4.
- **Speed 10 is reserved for hard processing** (grinding nuts, ice crushing, making nut butters). Don't use it for normal mixing.
- **The soft/slow-stir icon** is what you select for gentle agitation during cooking — typically paired with Varoma or a temperature. It renders as the icon character in step text.

---

## Butterfly attachment

**There is no butterfly toggle in the editor.** The MyRecipes UI does not have a checkbox or icon to indicate "butterfly is mounted."

How to handle it:
- **Describe the butterfly in step text, leading the step.** Example: "Coloque la mariposa en el vaso. Añada la crema y bata **1 min/vel 3.5/OFF**." or in English: "Insert the butterfly. Add the cream and whip **1 min/Vel 3.5/OFF**."
- **Cap speed at vel 4** in any step that uses the butterfly. The machine will refuse higher speeds at runtime.
- **Remove the butterfly explicitly** if a later step needs higher speeds. Example: "Retire la mariposa. Añada el chocolate, triture **20 seg/vel 6**."

The TM7 enforces this at runtime, but the editor won't warn you at authoring time. It's your job as the recipe author to be explicit.

---

## Reverse direction

**There is no reverse-direction toggle visible in the MyRecipes editor.** Reverse blade direction (the counter-rotation that mixes without chopping — useful for risotto, paella, anything where you want to fold without shredding) is not exposed as a UI control.

How to handle it:
- **Describe it in step text** if a recipe genuinely needs it. Example: "Mezcle en sentido inverso **2 min/100°C/vel 1**."
- **In practice, most home-recipe steps don't need reverse direction.** It matters for delicate folding into hot starches and a handful of structural-integrity preparations. For 90% of recipes, forward direction at low speed (vel 1-2) does the job.

If you're translating a Vorwerk official recipe that uses reverse direction, the source step text will explicitly say "inverso" (Spanish) or "reverse" (English) — preserve that language in your custom recipe.

---

## Modes tab

The Modes tab in the MyRecipes editor exposes these special-purpose modes:

| Mode | What it does | When to use |
|------|--------------|-------------|
| **Dough** | Pulses motor with reverse direction to knead bread, pizza, pasta dough. Runtime is set in minutes; no temp or speed controls. | Any bread, pizza, pasta, brioche, focaccia. Always paired with a "Knead 2-3 min" step. |
| **Browning** | Holds high heat with the cooking sensor active to develop fond and color on aromatics, ground meat, onions. Replaces "sauté over high heat" steps. | Sofrito, soffritto, browning ground beef, caramelizing onions, building the base of stews and sauces. |
| **Turbo** | Maximum-power pulses for quick processing — chopping nuts, ice, frozen fruit, hard cheese. Each pulse is a short burst. | Pulverizing parmesan, chopping ice, breaking down whole nuts into coarse pieces. Don't use for fine purees (use speed 9-10 with time). |
| **Steaming** | Activates Varoma steam through the bowl + Varoma dish stack. Bowl simmers water; Varoma cooks above. | Steaming dumplings, vegetables, fish fillets, tamales. Pairs with Varoma temperature selection. |
| **Blend** | Optimized blending profile for smoothies, soups, sauces — ramps speed gradually for smoother results than a manual speed step. | Soups (especially hot ones with the lid steam vent), smoothies, emulsified sauces. |
| **Warm Up** | Holds low-to-moderate heat (the picker for this mode allows lower temps than the main temperature picker — useful for melting chocolate, proofing). | Melting chocolate at ~50°C, proofing dough at ~30°C, gently warming liquids without scalding. **This is the closest thing to a low-temp option in MyRecipes.** |
| **Rice Cooker** | Cooks rice with a preset water-ratio and time-based program. Different rice types selectable. | White rice, brown rice, basmati, jasmine. Not for risotto (use Browning + manual cooking steps for that). |

### Most useful by recipe type

- **Baking / bread:** Dough mode, optionally Warm Up for proofing.
- **Stews / braises / soups:** Browning mode for the base, then manual temp + time for the simmer, optionally Blend at the end.
- **Desserts (mousses, ganache):** Warm Up for chocolate melting and gentle warming. Butterfly + manual speed for whipping cream. Off-Thermomix saucepan work for sugar syrups.
- **Quick sauces / dips:** Turbo for chopping aromatics, then manual speed steps.
- **Steamed dishes (Asian dumplings, fish):** Steaming mode.
- **Rice-based meals:** Rice Cooker for the rice; assemble toppings separately.

---

## Workarounds catalog

For every technique that the editor's constraints block, here's the workaround.

### Sabayon / pâte à bombe

**Problem:** Classical pâte à bombe streams hot sugar syrup (118-121°C) into whipping yolks held at ~70-85°C. The TM7 can't hold yolks at 70-85°C inside the jug via MyRecipes.

**Workaround:**
1. Cook the sugar syrup **off-Thermomix in a saucepan** with a candy thermometer to soft-ball (118-120°C).
2. While the syrup cooks, start whipping the yolks in the TM7 with the butterfly at vel 3.5-4 (room temperature, no heat).
3. With the TM7 still running, **stream the hot syrup slowly through the lid hole** onto the whipping yolks. The kinetic energy of the syrup hitting the cool yolks is what cooks them — you don't need the jug to heat.
4. Continue whipping until the mixture cools to body temperature (5-7 minutes total).

This is the canonical example documented in `2026.05.30.mousse-dulce-de-leche-pate-a-bombe.md`.

### Melting chocolate

**Problem:** Dark chocolate melts at 45-50°C; milk and white at 40-45°C. Below picker minimum.

**Workarounds (in order of preference):**

1. **Warm Up mode** if the temp selector inside Warm Up allows ~50°C. Add chopped chocolate, run for 3-4 minutes on soft-stir, check, repeat.
2. **Microwave in 20-second bursts**, stirring between. Faster and more controllable.
3. **Bain-marie** (chocolate in a heatproof bowl over a saucepan of barely-simmering water). Most reliable for tempering-adjacent work.

Don't try to melt chocolate at 100°C in the jug — you'll scorch it.

### Proofing dough

**Problem:** Yeast doughs want 27-32°C for the first rise. Not available.

**Workarounds:**

1. **Warm Up mode** at its lowest setting, if it supports ~30°C, for short pulses. Don't run continuously — you'll cook the yeast.
2. **Rest at room temperature** in a warm spot (top of the fridge, near a sunny window). Slower but reliable. Typical 1-2 hour rise becomes 2-3 hours.
3. **Oven proofing:** turn the oven on for 30 seconds, off, then put covered dough inside with a bowl of hot water. Stable ~28-30°C environment.

For most home bakers, the room-temperature workaround is fine — just plan more time.

### Gelatin softening / liquefying

**Problem:** Gelatin sheets bloom in cold water (no heat needed), then need to dissolve at ~60-65°C. The 60-65°C step is below picker minimum.

**Workaround:**

1. **Bloom outside the TM7** in cold water for 5-10 minutes.
2. **Squeeze out excess water.**
3. **Microwave 10-15 seconds** to liquefy. Don't boil — boiling kills gelling power.
4. **Stir the warm liquid gelatin into your base** at the appropriate step.

This is the cleanest path. The TM7 jug isn't useful here at all.

### Tempering chocolate

**Problem:** Requires holding chocolate at precise temperatures (raise to 45-50°C, cool to 27°C, re-warm to 31-32°C). No realistic way to do this in MyRecipes.

**Workaround:**

**Move it outside the TM7 entirely.** Use a marble slab + bench scraper, or a chocolate temperer, or the tabling/seeding method with a thermometer on the counter. The TM7 is not a tempering tool.

If your recipe requires tempered chocolate (shells, dipped truffles, glossy finishes), document it as a prep step **before** the Thermomix steps begin: "Antes de empezar: temple 200 g de chocolate amargo y reserve a temperatura ambiente."

### Crème anglaise / custard

**Problem:** Yolks + milk thicken at 82-85°C. Below picker minimum.

**Workaround:**

1. **Heat milk in the TM7 to 90°C** (lowest available high temp that won't scorch).
2. **Temper the yolks off-Thermomix** by ladling some hot milk into yolks + sugar in a bowl, whisking constantly.
3. **Return tempered mixture to the jug** and run at 90°C / vel 2 for 2-3 minutes until visibly thickened (coats the back of a spoon).
4. **Strain immediately** through a fine sieve to catch any cooked yolk bits.

This is forgiving — 90°C is hotter than ideal but if you keep agitation high and pull early, you'll get a smooth custard.

### Butter softening / room-temp butter

**Problem:** "Softened butter" needs ~20°C. Not a setting.

**Workaround:**

1. **Cut cold butter into 1-cm cubes**, leave on the counter 30-60 minutes before starting the recipe. Build this into the prep step in the description, not as a Thermomix step.
2. **Microwave 10 seconds at low power** if you're in a hurry.

Don't try to soften butter in the TM7 jug — it'll either stay solid or fully melt.

### Yogurt making

**Problem:** Cultures need 40-45°C hold for 6-12 hours.

**Workaround:**

The TM7 is not a yogurt maker. **Use a dedicated yogurt-maker, instant pot with yogurt function, or oven-with-light-on setup.** Don't try to express this in MyRecipes.

---

## Ingredient panel constraints

The MyRecipes editor includes an ingredient panel — the **scale icon** on each step lets you link ingredients to that specific step. When linked correctly, the guided-cooking flow on the TM7 shows the user **only the ingredients needed for the current step** when they reach that step, in the right quantities.

### Why this matters

- **Reduces cognitive load on the cook.** They don't see "300 g cream + 200 g dulce de leche + 4 eggs + 1 tbsp vanilla" all at once. They see "300 g cream" when it's time to whip cream, then "200 g dulce de leche" when it's time to fold.
- **Improves mise-en-place.** The user can pre-portion ingredients knowing which group goes with which step.
- **Cookidoo auto-renders the inline setting chip** based on the link — if vel 3.5 is set on the step and the cream is linked, the chip appears next to the cream callout.

### Always link

- Every ingredient should be linked to **at least one step** — the step where it's added to the jug or used.
- If an ingredient appears in multiple steps (e.g., reserved cream for decoration), link it to **both** steps.
- Ingredients used only for decoration / garnish go in the final assembly step.

### Format reminder

Ingredient line format in the ingredient list panel:

```
[quantity] [unit] de [name]
/ [optional prep note]
```

Examples:
- `250 g de jitomate guaje / en cuartos`
- `300 g de crema de leche 35% / muy fría`
- `4 huevos enteros / a temperatura ambiente`
- `1 cda de azúcar`
- `200 g de dulce de leche La Salamandra`

The prep note (after the `/`) tells the user how to prep the ingredient **before** dropping it in the jug.

---

## Visual reference: what you want → how to express it

| What you want to do | How to express it in MyRecipes |
|---------------------|--------------------------------|
| Hold yolks at 75°C while whipping (sabayon) | Cook sugar syrup off-Thermomix in saucepan; stream into whipping yolks in TM7 (no heat) |
| Melt 200g dark chocolate | Warm Up mode at lowest temp, OR microwave 20-sec bursts |
| Proof bread dough at 30°C for 1 hour | Warm Up mode (short pulses), OR room temperature for 2-3 hours |
| Soften gelatin | Bloom outside, microwave 10-15 sec to liquefy, stir into base |
| Temper chocolate to 32°C | Outside the TM7 entirely — marble slab or seeding method |
| Make crème anglaise at 82°C | Heat milk to 90°C in TM7, temper yolks off-Thermomix, return to jug at 90°C/vel 2/3 min |
| Soften butter to room temp | Cube cold butter, rest on counter 30-60 min before starting |
| Whip 300g cream to soft peaks | Insert butterfly, **1 min/Vel 3.5/OFF**, watch through lid, stop at soft peaks |
| Whip cream to stiff peaks | Insert butterfly, start at **1 min/Vel 3.5/OFF**, check, run additional 30 sec increments |
| Knead pizza dough | Dough mode, 2-3 min |
| Brown ground beef | Browning mode, add beef + aromatics, 4-5 min |
| Steam dumplings | Steaming mode with Varoma dish; bowl filled with water, dumplings in Varoma |
| Cook rice | Rice Cooker mode with appropriate rice type selected |
| Make a hot puréed soup | Cook base manually with temp + time, finish with Blend mode for smoothness |
| Make a smoothie | Blend mode |
| Grind parmesan | Turbo mode, 3-5 short pulses |
| Reduce a sauce | Temp 100°C, soft-stir icon, lid removed (described in step text), run until reduced |
| Mix without chopping (folding) | Soft-stir icon at vel 1 or 2; describe "en sentido inverso" in step text if needed |
| Make a sugar syrup (118°C soft-ball) | Off-Thermomix in saucepan with candy thermometer |

---

## Authoring checklist

Before you finalize a recipe in MyRecipes, walk through this:

- [ ] Every step starts with an imperative verb.
- [ ] Every step is 1-2 sentences max.
- [ ] Machine settings are in bold, inline, formatted "[number] [unit]/[parameter]/[parameter]" — and not repeated in prose.
- [ ] No quantities in step text. Quantities live in the ingredient panel.
- [ ] One machine setting per step (or zero).
- [ ] Every ingredient is linked to at least one step via the scale icon.
- [ ] Butterfly steps cap at vel 4, and "Coloque la mariposa" appears in the step text.
- [ ] Any step that calls for <100°C heat has been redesigned (off-Thermomix, microwave, Warm Up mode, or room temp).
- [ ] Useful Items field lists any external tools (saucepan, candy thermometer, microwave, bain-marie, marble slab).
- [ ] Description is short and aspirational, 1-2 sentences.
- [ ] Tips section captures coaching that doesn't belong in steps (brand recommendations, doneness cues, substitutions, "watch through lid and stop at soft peaks").

---

## When in doubt

The TM7 MyRecipes editor was designed for the recipes Vorwerk officially publishes — which are themselves designed around the editor's constraints. If you're translating a classical pastry technique or a restaurant-kitchen method, expect to redesign 1-3 steps to move outside the Thermomix. That's not a failure of the tool. That's the tool telling you which parts of the recipe it's good at and which parts belong elsewhere in your kitchen.

Lean on the Useful Items field and the Tips section to capture everything the editor itself can't express. The user reading the guided-cooking flow on the machine will still see the saucepan-and-thermometer step at the right point in the sequence — it just won't be a Thermomix-driven step.
