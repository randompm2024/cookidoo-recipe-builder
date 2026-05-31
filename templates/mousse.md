# Mousse template (Cookidoo MyRecipes format)

Use this template when authoring mousses, parfaits, bavarois, and other light cold desserts that combine a whipped aerator (cream and/or eggs) with a flavor base. It assumes Thermomix TM7 + Mariposa and follows Vorwerk's official step style: verb-led imperatives, machine settings inline in bold, quantities only in the ingredient panel, tips separated from steps.

If the recipe is a baked dessert, custard cooked above 100°C, or a churned ice cream, use a different template — this one is optimized for cold-set whipped desserts.

The canonical reference recipe is `/Users/teddyfay/Desktop/Teddy Vault/991- outputs/2026.05.30.mousse-dulce-de-leche-pate-a-bombe.md`. Read that first if anything below feels ambiguous.

---

## How to use this template

1. Ask the user which language to produce output in (English / Spanish / source language). Default to Spanish for Argentine recipes, English otherwise.
2. Fill in every `[bracketed placeholder]` with recipe-specific content.
3. Adjust the step count based on the variant — basic mousses skip the syrup step, gelatin mousses add a bloom step, italian-meringue mousses split the whites into a separate whip.
4. Keep the Thermomix settings as defaults (Vel 3.5 / 1 min for cream, Vel 4 / 3 min for eggs). Only deviate if the recipe explicitly requires it and you can justify why.
5. Keep `Manual:` lines in each step — those map 1:1 to the TM7 MyRecipes Manual dropdown (Time / Temperature / Speed). They tell the user exactly what to punch in.
6. Quantities live in the ingredient list. Step text references ingredients by name only ("la crema", "el dulce de leche", "las yemas"). Never write "Agregar 300 g de X" in a step.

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

Standard set for any mousse — keep all of these in unless the variant truly doesn't need one:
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

The standard mousse arc is 9-10 steps. Adjust based on variant (notes on each step below).

---

**Step 1.** Coloque la mariposa, la crema y la vainilla en el vaso, bata **1 min/vel 3.5** hasta picos suaves. Transfiera a un bol y refrigere. Retire la mariposa, lave y seque el vaso.
- *Vincular ingredientes:* crema de leche, extracto de vainilla
- *Manual:* 1:00 / OFF / Vel 3.5

> English version: Place the butterfly, cream, and vanilla in the bowl, whip **1 min/speed 3.5** until soft peaks. Transfer to a bowl and refrigerate. Remove the butterfly, wash and dry the bowl.
>
> Coaching note for tips section: tell the user to watch through the lid and stop the moment soft peaks form — at Vel 3.5 / 1 min, 300 g of cream is usually right around the minute mark, but it can come earlier. Vel 4 / 2 min over-whips to grainy. This calibration is from the user's own TM7.

---

**Step 2.** En una cacerolita aparte, hierva el azúcar y el agua hasta alcanzar **118 °C** (punto de bola blanda). Retire del fuego y mantenga tibio.
- *Vincular ingredientes:* azúcar, agua
- *Manual:* ninguno

> English version: In a small saucepan off the Thermomix, boil the sugar and water until **118 °C** (soft-ball stage). Remove from heat and keep warm.
>
> Why off-Thermomix: TM7 MyRecipes Manual dropdown only allows OFF or 100°C–220°C. Sugar syrup needs precise low-temp tracking via thermometer — the saucepan is more reliable. Skip this step entirely for no-egg variants, gelatin variants, or basic whipped-cream mousses.

---

**Step 3.** Coloque la mariposa, las yemas, los huevos y la sal en el vaso, bata **3 min/vel 4** hasta pálido y espumoso.
- *Vincular ingredientes:* yemas de huevo, huevos, sal
- *Manual:* 3:00 / OFF / Vel 4

> English version: Place the butterfly, yolks, eggs, and salt in the bowl, whip **3 min/speed 4** until pale and foamy.
>
> For italian-meringue variants: substitute "las claras y la sal" and use the whites here instead of whole eggs + yolks. Whip until soft peaks first, then move to Step 4.

---

**Step 4.** Sin detener el motor, retire el cubilete y vierta el almíbar caliente en hilo fino por el orificio de la tapa. Continúe batiendo **6 min/vel 4** hasta cinta. Transfiera a un bol grande. Retire la mariposa.
- *Vincular ingredientes:* ninguno
- *Manual:* 6:00 / OFF / Vel 4

> (Translate to English following the pattern of Steps 1-3.)

---

**Step 5.** Ablande [la base de sabor — e.g., el dulce de leche, el chocolate fundido, el puré de frutas reducido] en un bol mediano con espátula. Incorpore ¼ del pâte à bombe con movimientos envolventes.
- *Vincular ingredientes:* [flavor base]
- *Manual:* ninguno

> (Translate to English.)
>
> The "¼ first, rest later" pattern is critical: tempering the dense flavor base with a small portion of light pâte à bombe brings their textures closer before the full combine. Skipping this gives you streaks and lumps.

---

**Step 6.** Vuelque la mezcla [de base de sabor] en el bol grande con el resto del pâte à bombe. Integre con espátula con movimientos envolventes.
- *Vincular ingredientes:* ninguno
- *Manual:* ninguno

---

**Step 7.** Incorpore la crema batida en 3 tandas, con movimientos envolventes, hasta homogeneizar.
- *Vincular ingredientes:* ninguno
- *Manual:* ninguno

> 3 tandas (3 additions) is the standard fold pattern: first third deflates a bit to lighten, second and third preserve aeration. Don't combine in one shot — the cream collapses.

---

**Step 8.** Reparta en [N] copas. Cubra con film en contacto.
- *Vincular ingredientes:* ninguno
- *Manual:* ninguno

> "Film en contacto" = plastic wrap pressed directly onto the surface of the mousse, no air gap. Prevents skin formation in the fridge.

---

**Step 9.** Refrigere mínimo **4 horas**, idealmente toda la noche.
- *Vincular ingredientes:* ninguno
- *Manual:* ninguno

> For semifreddo variants: replace with "Congele mínimo **6 horas**, idealmente toda la noche." Serve straight from the freezer; the eggs in the pâte à bombe prevent it from going rock-solid.

---

**Step 10.** Decore con [garnish] y [garnish]. Sirva.
- *Vincular ingredientes:* [garnish 1], [garnish 2]
- *Manual:* ninguno

> (Translate to English.)

---

## Tips

Coaching that doesn't belong inside a step goes here. Keep it practical — brand recommendations, substitutions, things to watch for, variations.

- **Sobre el almíbar (118 °C):** es el "punto de bola blanda". Una gota en agua fría forma una bolita blanda. Sin termómetro, cocinar 5 min a fuego medio tras el primer hervor.
- **Timing del almíbar y los huevos:** mientras se cocina el almíbar, tenga la mariposa y los huevos listos en el vaso para volcarlo apenas esté a punto. Si pasan más de 1-2 min entre que el almíbar llega al punto y los huevos están batidos, el almíbar cristaliza. Si pasa, agregue un chorrito mínimo de agua caliente y revuelva suave.
- **Sobre la crema:** debe estar bien fría, en vaso limpio y seco. **Pare apenas haga picos suaves** (puede llegar antes del minuto); si se pasa, se vuelve granulosa irreversible. Mire por la tapa y detenga el motor manualmente si es necesario.
- **Textura final:** mousse sin gelatina queda suave estilo mousse au chocolat francesa. No se desmolda, se sirve en copa con cuchara.
- **Marcas recomendadas:** [add brand recs specific to the flavor base — for dulce de leche: La Salamandra (más cremosa), Havanna (clásica), Chimbote (más intensa). For chocolate: Cacao Barry, Valrhona, Callebaut.]
- **Variantes (agregar a la base de sabor en el paso 5):** [list 2-3 flavor twists — e.g., 1 cda de ron oscuro, 1 cdita de café instantáneo, ralladura de media naranja]

---

# Variants — how to adapt this template

## Variant: With gelatin (sets firmer, can be unmolded)

Add to ingredient list:
- 6 g de gelatina en láminas (o 7 g en polvo)
- 30 g de leche o agua / para hidratar

Insert a new step between Step 5 and Step 6:

**Step 5b.** Hidrate la gelatina en agua fría 5 min. Caliente la leche en el microondas 15 segundos, disuelva la gelatina escurrida. Incorpore a la base de sabor antes de combinar con el pâte à bombe.
- *Vincular ingredientes:* gelatina, leche o agua
- *Manual:* ninguno

Why microwave for warming: TM7 can't hit the 50-60°C needed to dissolve gelatin without going to full boil. 15 seconds in the microwave is faster and safer.

---

## Variant: Italian meringue (whites only, no yolks)

Replace Step 3 ingredients with egg whites only. Whip to soft peaks first (about 2 min/Vel 4), then stream syrup in Step 4. The pâte à bombe becomes italian meringue. Result is lighter, more marshmallow-like.

Useful when:
- The flavor base is already rich enough that yolks would push it over (cream cheese, white chocolate)
- You want a stark white mousse (fruit purees)

---

## Variant: No eggs (cream + condensed milk + flavor)

Skip Steps 2, 3, 4 entirely. Replace with a single step:

**Step 2 (no-egg variant).** Combine la leche condensada con [la base de sabor] en un bol mediano hasta homogeneizar.
- *Vincular ingredientes:* leche condensada, [flavor base]
- *Manual:* ninguno

Then jump to Step 7 (fold cream into the combined base). Total step count drops to 6-7.

Trade-off: less aeration, denser texture, closer to a chocolate ganache mousse than a French mousse. Good for beginner home cooks or when raw-egg concerns matter.

---

## Variant: Semifreddo (frozen)

Same recipe as the pâte à bombe base. Two changes:
- Step 8: portion into a loaf pan lined with film (or individual molds), not copas
- Step 9: replace "Refrigere 4 horas" with "Congele 6 horas, idealmente toda la noche"
- Optional Step 10: desmolde, corte en rebanadas, sirva con coulis de frutas

The egg content keeps it scoopable straight from the freezer. Don't make this variant without eggs — without them it freezes solid.

---

## Variant: Layered parfait

Build in clear copas with alternating layers of mousse and:
- Crumbled cookies (alfajores, oreos, biscotti)
- Fruit compote (frutos rojos, mango, durazno)
- Caramel sauce or chocolate ganache

Adjust Step 8 to describe the layering order. Add the layer ingredients to the ingredient list. Tip: chill each layer 15 min before adding the next so they don't bleed.

---

# Final checklist before submitting to Cookidoo

- [ ] Every step starts with an imperative verb (Coloque, Bata, Transfiera, Incorpore, Vuelque, Reparta, Refrigere, Decore, Sirva)
- [ ] No quantities anywhere in step text — all in the ingredient panel
- [ ] Machine settings inline in bold using format `**X min/vel Y**` or `**X min/Varoma/vel Y**`
- [ ] One machine setting per step (or zero)
- [ ] Steps are 1-2 sentences max
- [ ] Description is short and aspirational, not technique-explainy
- [ ] Tips section absorbs all coaching that doesn't belong in steps
- [ ] Names are in canonical form (Argentine Spanish: manteca, crema de leche, dulce de leche)
- [ ] Cream whip defaults to **1 min / Vel 3.5 / OFF** with a tip telling the user to watch through the lid
- [ ] All sub-100°C heat steps moved off-Thermomix (saucepan or microwave)
