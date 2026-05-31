# Mousse template (Cookidoo MyRecipes format) — v0.2.0

Use this template when authoring mousses, parfaits, bavarois, and other light cold desserts that combine a whipped aerator (cream and/or eggs) with a flavor base. Assumes Thermomix TM7 + Mariposa. Follows Vorwerk's official step style: verb-led imperatives, machine settings inline in bold, quantities only in the ingredient panel, tips separated from steps.

If the recipe is a baked dessert, a custard cooked above 100°C, or a churned ice cream, use a different template — this one is optimized for cold-set whipped desserts.

The canonical reference recipe is `/Users/teddyfay/Desktop/Teddy Vault/991- outputs/2026.05.30.mousse-dulce-de-leche-pate-a-bombe.md`. Read that first if anything below feels ambiguous.

---

## CRITICAL — read this before producing output

**Each step in this template is THREE separate UI actions inside Cookidoo MyRecipes.** Do NOT paste a step's markdown block into one field. That was the v0.1.0 failure mode: the user pasted entire blocks into "Describe step", the asterisks rendered as bold text inline, the "Vincular ingredientes:" and "Manual:" labels showed up as literal text, no settings chip appeared in guided cooking, and no ingredients were linked.

For every step, the user performs these three actions in order:

- 🅰 **TYPE** plain prose into the "Describe step" text field
- 🅱 **TAP the fan icon** (windmill-shaped) → Manual tab → enter Time / Temperature / Speed → green check
- 🅲 **TAP the scale icon** (dumbbell-shaped) → Linked tab → check the ingredients used in this step → green check

Then tap the green check at the bottom of the step to confirm. Tap "+" to add the next step.

If a step has no Thermomix action, 🅱 says SKIP. If a step uses no ingredients from the panel, 🅲 says SKIP. Never paste the prose plus the labels plus the settings as one block — they are separate fields in Cookidoo.

---

## How to use this template

1. Ask the user which language to produce output in (English / Spanish / source language). Default to Spanish for Argentine recipes, English otherwise.
2. Fill in every `[bracketed placeholder]` with recipe-specific content.
3. Adjust the step count based on the variant — basic mousses skip the syrup step, gelatin mousses add a bloom step, italian-meringue mousses split the whites into a separate whip.
4. Keep the Thermomix settings as defaults (Vel 3.5 / 1 min for cream, Vel 4 / 3 min for eggs). Only deviate if the recipe explicitly requires it and you can justify why.
5. The 🅱 fan-icon line maps 1:1 to the TM7 MyRecipes Manual dropdown (Time / Temperature / Speed). Those values are what the user punches in.
6. Quantities live in the ingredient list. Step text references ingredients by name only ("la crema", "el dulce de leche", "las yemas"). Never write "Agregar 300 g de X" in a step.

---

## Top-of-recipe entry checklist

Tell the user to enter fields in Cookidoo in this exact order. Minimizes re-edits.

1. **Title** — Mousse de [flavor]
2. **Description** — the short aspirational 1-2 sentence one
3. **Preparation time** — active time only
4. **Total time** — active + chill
5. **Portions** — usually 6
6. **Difficulty** — Fácil / Media / Difícil (most pâte à bombe mousses are Media)
7. **Devices & Accessories** — add Mariposa via Edit if it's not already on the TM7 default
8. **Useful Items** — bols, espátula, film, copas, plus cacerolita and termómetro for syrup variants
9. **Ingredients** — each row entered separately, prep notes after "/"
10. **Preparation steps** — each step is 3 actions (see below)
11. **Tips** — each tip a SEPARATE entry. Tap "+" between each one. Do NOT paste a paragraph with `-` characters.
12. **Save**

---

# Mousse de [flavor]

[Brief, aspirational 1-2 sentence description. Sell the dish. Mention the technique only if it's a hook (pâte à bombe, italian meringue, sin gelatina). Skip explanations — those go in tips.]

Example: Mousse suave y aireada de [flavor base], montada con la técnica francesa de pâte à bombe. Sin gelatina. Perfecta para servir en copas.

---

## Campos generales

| Campo | Valor |
|---|---|
| **Título** | Mousse de [flavor] |
| **Descripción** | [1-2 sentence aspirational description, same as above] |
| **Tiempo de preparación** | [active time, e.g., 25 min] |
| **Tiempo total** | [active + chill, e.g., 4 h 25 min] |
| **Porciones** | [usually 6 for a standard mousse batch] |
| **Dificultad** | [Fácil / Media / Difícil — most mousses are Media because of timing the syrup] |

---

## Devices & Accessories

Always for mousses:
- Thermomix TM7
- Mariposa

## Useful Items

Standard set for any mousse:
- Bol grande (para combinar la mousse final)
- Bol mediano (para ablandar la base de sabor)
- Espátula de silicona
- Film transparente
- [N] copas o vasos de postre

Add for syrup-based mousses (pâte à bombe, italian meringue):
- Cacerolita pequeña
- Termómetro de cocina

Add for gelatin mousses:
- Bol chico (para hidratar la gelatina)

Add for frozen variants (semifreddo):
- Molde de bizcocho o terrina (si no se sirve en copa)

---

## Ingredientes

Each line below = one row in the Cookidoo ingredient panel. Format: `[quantity] [unit] de [name] / [optional prep note]`. The prep note is the second line in Cookidoo (the "/" is rendered as a line break under the ingredient).

Quantities NEVER appear in the step text. The ingredient panel is the single source of truth.

1. [300 g de crema de leche 35% / muy fría]
2. [1 cdita de extracto de vainilla, opcional]
3. [main flavor base, e.g., 320 g de chocolate semiamargo / fundido y a temperatura ambiente]
4. [sweetener if needed, e.g., 100 g de azúcar]
5. [liquid for syrup if pâte à bombe, e.g., 35 g de agua]
6. [eggs/yolks if applicable, e.g., 4 yemas de huevo]
7. [eggs/yolks if applicable, e.g., 2 huevos]
8. [1 pizca de sal fina]
9. [garnish 1, e.g., Sal en escamas / para terminar]
10. [garnish 2, e.g., 50 g de nueces tostadas / picadas, para terminar]

Adjust the list based on the variant:
- **Pâte à bombe** (canonical): cream + vanilla + sugar + water + yolks + whole eggs + salt + flavor base + garnishes
- **Italian meringue**: cream + vanilla + sugar + water + egg whites + salt + flavor base + garnishes
- **With gelatin**: cream + flavor base + milk/cream for bloom + gelatin sheets or powder + sweetener + garnishes
- **No eggs**: cream + flavor base + condensed milk (or other sweetened liquid) + garnishes
- **Semifreddo**: cream + yolks + sugar + water (for bombe) + flavor base — freeze instead of refrigerate

---

## Preparación

The standard pâte à bombe mousse arc is 9-10 steps. Each step is THREE Cookidoo UI actions. Adjust the count based on variant (notes below).

---

### Step 1 — Batir la crema

🅰 **TYPE** this into "Describe step":
> Coloque la mariposa, la crema y la vainilla en el vaso, bata **1 min/vel 3.5** hasta picos suaves. Transfiera a un bol y refrigere. Retire la mariposa, lave y seque el vaso.

🅱 **TAP the fan icon** → Manual tab → Time: **1** min **0** sec / Temperature: **OFF** / Speed: **3.5** → green check

🅲 **TAP the scale icon** → Linked tab → check **crema de leche** + **extracto de vainilla** → green check

✅ Confirm step. Tap "+" to continue.

> English version of 🅰 prose: Place the butterfly, cream, and vanilla in the bowl, whip **1 min/speed 3.5** until soft peaks. Transfer to a bowl and refrigerate. Remove the butterfly, wash and dry the bowl.
>
> Coaching note for Tips section (NOT the step): tell the user to watch through the lid and stop the moment soft peaks form. At Vel 3.5 / 1 min, 300 g of cream usually finishes right around the minute mark but can come earlier. Vel 4 / 2 min over-whips to grainy. Calibration is from the user's own TM7.

---

### Step 2 — Almíbar a 118°C (fuera del Thermomix)

🅰 **TYPE** this into "Describe step":
> En una cacerolita aparte, hierva el azúcar y el agua hasta alcanzar **118 °C** (punto de bola blanda). Retire del fuego y mantenga tibio.

🅱 SKIP (no Thermomix action — el almíbar se hace en la hornalla)

🅲 **TAP the scale icon** → Linked tab → check **azúcar** + **agua** → green check

✅ Confirm step. Tap "+" to continue.

> English version of 🅰: In a small saucepan off the Thermomix, boil the sugar and water until **118 °C** (soft-ball stage). Remove from heat and keep warm.
>
> Why off-Thermomix: TM7 MyRecipes Manual dropdown only allows OFF or 100°C–220°C. Sugar syrup needs precise low-temp tracking via thermometer — the saucepan is more reliable. Skip this step entirely for no-egg variants, gelatin variants, or basic whipped-cream mousses.

---

### Step 3 — Batir los huevos

🅰 **TYPE** this into "Describe step":
> Coloque la mariposa, las yemas, los huevos y la sal en el vaso, bata **3 min/vel 4** hasta pálido y espumoso.

🅱 **TAP the fan icon** → Manual tab → Time: **3** min **0** sec / Temperature: **OFF** / Speed: **4** → green check

🅲 **TAP the scale icon** → Linked tab → check **yemas de huevo** + **huevos** + **sal** → green check

✅ Confirm step. Tap "+" to continue.

> English version of 🅰: Place the butterfly, yolks, eggs, and salt in the bowl, whip **3 min/speed 4** until pale and foamy.
>
> For italian-meringue variants: swap to "las claras y la sal" — use whites only here instead of whole eggs + yolks. Whip to soft peaks first, then move to Step 4.

---

### Step 4 — Pâte à bombe (verter almíbar en hilo)

🅰 **TYPE** this into "Describe step":
> Sin detener el motor, retire el cubilete y vierta el almíbar caliente en hilo fino por el orificio de la tapa. Continúe batiendo **6 min/vel 4** hasta cinta. Transfiera a un bol grande. Retire la mariposa.

🅱 **TAP the fan icon** → Manual tab → Time: **6** min **0** sec / Temperature: **OFF** / Speed: **4** → green check

🅲 SKIP (los ingredientes vinculados ya están en Step 2 y Step 3)

✅ Confirm step. Tap "+" to continue.

> English version of 🅰: Without stopping the motor, remove the cup and pour the hot syrup in a thin stream through the lid hole. Continue whipping **6 min/speed 4** to ribbon stage. Transfer to a large bowl. Remove the butterfly.

---

### Step 5 — Ablandar la base de sabor y atemperar

🅰 **TYPE** this into "Describe step":
> Ablande [la base de sabor — e.g., el dulce de leche, el chocolate fundido, el puré de frutas reducido] en un bol mediano con espátula. Incorpore ¼ del pâte à bombe con movimientos envolventes.

🅱 SKIP (mezcla manual con espátula)

🅲 **TAP the scale icon** → Linked tab → check **[flavor base]** → green check

✅ Confirm step. Tap "+" to continue.

> The "¼ first, rest later" pattern is critical: tempering the dense flavor base with a small portion of light pâte à bombe brings their textures closer before the full combine. Skipping this gives streaks and lumps.

---

### Step 6 — Combinar base de sabor con el resto del pâte à bombe

🅰 **TYPE** this into "Describe step":
> Vuelque la mezcla de [base de sabor] en el bol grande con el resto del pâte à bombe. Integre con espátula con movimientos envolventes.

🅱 SKIP

🅲 SKIP (los ingredientes ya están vinculados en pasos anteriores)

✅ Confirm step. Tap "+" to continue.

---

### Step 7 — Incorporar la crema en 3 tandas

🅰 **TYPE** this into "Describe step":
> Incorpore la crema batida en 3 tandas, con movimientos envolventes, hasta homogeneizar.

🅱 SKIP

🅲 SKIP

✅ Confirm step. Tap "+" to continue.

> 3 tandas (3 additions) is the standard fold pattern: first third deflates a bit to lighten, second and third preserve aeration. Don't combine in one shot — the cream collapses.

---

### Step 8 — Repartir en copas

🅰 **TYPE** this into "Describe step":
> Reparta en [N] copas. Cubra con film en contacto.

🅱 SKIP

🅲 SKIP

✅ Confirm step. Tap "+" to continue.

> "Film en contacto" = plastic wrap pressed directly onto the surface of the mousse, no air gap. Prevents skin formation in the fridge.

---

### Step 9 — Refrigerar

🅰 **TYPE** this into "Describe step":
> Refrigere mínimo **4 horas**, idealmente toda la noche.

🅱 SKIP

🅲 SKIP

✅ Confirm step. Tap "+" to continue.

> For semifreddo variants: replace 🅰 prose with "Congele mínimo **6 horas**, idealmente toda la noche." Serve straight from the freezer; the eggs in the pâte à bombe prevent it from going rock-solid.

---

### Step 10 — Decorar y servir

🅰 **TYPE** this into "Describe step":
> Decore con [garnish 1] y [garnish 2]. Sirva.

🅱 SKIP

🅲 **TAP the scale icon** → Linked tab → check **[garnish 1]** + **[garnish 2]** → green check

✅ Confirm step. Done — tap Save at the top.

---

## Tips

Each bullet below goes into Cookidoo as a SEPARATE Tip entry. Tap "+" after each one to add a new tip. Do NOT paste this whole section as one paragraph with dashes — Cookidoo will render the dashes as literal text, not as a bulleted list.

- **Sobre el almíbar (118 °C):** es el "punto de bola blanda". Una gota en agua fría forma una bolita blanda. Sin termómetro, cocinar 5 min a fuego medio tras el primer hervor.
- **Timing del almíbar y los huevos:** mientras se cocina el almíbar, tenga la mariposa y los huevos listos en el vaso para volcarlo apenas esté a punto. Si pasan más de 1-2 min entre que el almíbar llega al punto y los huevos están batidos, el almíbar cristaliza. Si pasa, agregue un chorrito mínimo de agua caliente y revuelva suave.
- **Sobre la crema:** debe estar bien fría, en vaso limpio y seco. **Pare apenas haga picos suaves** (puede llegar antes del minuto); si se pasa, se vuelve granulosa irreversible. Mire por la tapa y detenga el motor manualmente si es necesario.
- **Textura final:** mousse sin gelatina queda suave estilo mousse au chocolat francesa. No se desmolda, se sirve en copa con cuchara.
- **Marcas recomendadas:** [add brand recs specific to the flavor base — for dulce de leche: La Salamandra (más cremosa), Havanna (clásica), Chimbote (más intensa). For chocolate: Cacao Barry, Valrhona, Callebaut.]
- **Variantes (agregar a la base de sabor en el paso 5):** [list 2-3 flavor twists — e.g., 1 cda de ron oscuro, 1 cdita de café instantáneo, ralladura de media naranja]

---

# Variants — how to adapt the step blocks above

Each variant below shows the changed step(s) in the new 3-action format. Steps not listed stay the same as the canonical pâte à bombe arc.

## Variant: With gelatin (sets firmer, can be unmolded)

Add to ingredient list:
- 6 g de gelatina en láminas (o 7 g en polvo)
- 30 g de leche o agua / para hidratar

Insert this new step between Step 5 and Step 6:

### Step 5b — Hidratar y disolver gelatina

🅰 **TYPE** this into "Describe step":
> Hidrate la gelatina en agua fría 5 min. Caliente la leche en el microondas 15 segundos, disuelva la gelatina escurrida. Incorpore a la base de sabor antes de combinar con el pâte à bombe.

🅱 SKIP (microondas y mezcla manual)

🅲 **TAP the scale icon** → Linked tab → check **gelatina** + **leche o agua** → green check

✅ Confirm step. Tap "+" to continue.

> Why microwave for warming: TM7 can't hit the 50-60°C needed to dissolve gelatin without going to full boil. 15 seconds in the microwave is faster and safer.

---

## Variant: Italian meringue (whites only, no yolks)

Replace Step 3 ingredients with egg whites only. Whip to soft peaks first, then stream syrup in Step 4 — the pâte à bombe becomes italian meringue.

### Step 3 (italian-meringue variant) — Batir las claras

🅰 **TYPE** this into "Describe step":
> Coloque la mariposa, las claras y la sal en el vaso, bata **2 min/vel 4** hasta picos suaves.

🅱 **TAP the fan icon** → Manual tab → Time: **2** min **0** sec / Temperature: **OFF** / Speed: **4** → green check

🅲 **TAP the scale icon** → Linked tab → check **claras de huevo** + **sal** → green check

✅ Confirm step. Tap "+" to continue.

Useful when:
- The flavor base is already rich enough that yolks would push it over (cream cheese, white chocolate)
- You want a stark white mousse (fruit purees)

---

## Variant: No eggs (cream + condensed milk + flavor)

Skip Steps 2, 3, 4 entirely. Replace with a single combine step, then jump to Step 7 (fold cream). Total step count drops to 6-7.

### Step 2 (no-egg variant) — Combinar leche condensada y base

🅰 **TYPE** this into "Describe step":
> Combine la leche condensada con [la base de sabor] en un bol mediano hasta homogeneizar.

🅱 SKIP

🅲 **TAP the scale icon** → Linked tab → check **leche condensada** + **[flavor base]** → green check

✅ Confirm step. Tap "+" to continue.

Trade-off: less aeration, denser texture, closer to a chocolate ganache mousse than a French mousse. Good for beginner home cooks or when raw-egg concerns matter.

---

## Variant: Semifreddo (frozen)

Same recipe as the pâte à bombe base. Two changes to existing steps:

### Step 8 (semifreddo variant) — Llenar molde

🅰 **TYPE** this into "Describe step":
> Vuelque la mezcla en un molde de bizcocho forrado con film. Cubra con film en contacto.

🅱 SKIP

🅲 SKIP

✅ Confirm step. Tap "+" to continue.

### Step 9 (semifreddo variant) — Congelar

🅰 **TYPE** this into "Describe step":
> Congele mínimo **6 horas**, idealmente toda la noche.

🅱 SKIP

🅲 SKIP

✅ Confirm step. Tap "+" to continue.

Optional Step 10: desmolde, corte en rebanadas, sirva con coulis de frutas. The egg content keeps it scoopable straight from the freezer. Don't make this variant without eggs — without them it freezes solid.

---

## Variant: Layered parfait

Build in clear copas with alternating layers of mousse and:
- Crumbled cookies (alfajores, oreos, biscotti)
- Fruit compote (frutos rojos, mango, durazno)
- Caramel sauce or chocolate ganache

Adjust Step 8 prose to describe the layering order. Add the layer ingredients to the ingredient list. Tip: chill each layer 15 min before adding the next so they don't bleed.

---

# Final checklist before submitting to Cookidoo

- [ ] Each step is broken into 🅰 / 🅱 / 🅲 — never a single block
- [ ] 🅰 prose starts with an imperative verb (Coloque, Bata, Transfiera, Incorpore, Vuelque, Reparta, Refrigere, Decore, Sirva)
- [ ] No quantities anywhere in 🅰 prose — all in the ingredient panel
- [ ] Machine settings inline in 🅰 prose using bold (`**1 min/vel 3.5**`) AND also entered via 🅱 fan icon
- [ ] 🅱 says SKIP when there's no Thermomix action — don't invent a dummy setting
- [ ] 🅲 ingredient links match what's actually used in that step's prose
- [ ] Each tip entered as a SEPARATE Tip in Cookidoo (tap "+" between each), never as one paragraph with dashes
- [ ] Description is short and aspirational, not technique-explainy
- [ ] Names are in canonical form (Argentine Spanish: manteca, crema de leche, dulce de leche)
- [ ] Cream whip defaults to **1 min / Vel 3.5 / OFF** with a tip telling the user to watch through the lid
- [ ] All sub-100°C heat steps moved off-Thermomix (saucepan or microwave) with 🅱 SKIP
- [ ] Top-of-recipe entry order followed: Title → Description → Times → Portions → Difficulty → Devices → Useful Items → Ingredients → Steps → Tips → Save
