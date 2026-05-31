# Savory main dish template (Cookidoo MyRecipes format) — v0.2.0

Use this template for one-pot mains cooked primarily in the Thermomix jug: Mexican tingas, Italian ragùs and Bolognese, Indian/Thai curries, stews, picadillos, chili, sloppy-joe-style fillings, braises, lentil and bean mains, pulled meats in sauce, shakshuka, ratatouille, etc.

It also covers the parallel "Mientras tanto" pattern where you steam a side (rice, vegetables, dumplings) in the Varoma basket on top of the jug while the main simmers below.

If the dish is mostly oven-roasted, grilled, or fried, this isn't the right template. If it's a dessert, baking, or pastry, use the appropriate template instead. This one assumes the bulk of the cook time happens inside the jug at Varoma, 100°C, or Browning.

---

## ⚠ READ THIS BEFORE YOU START — Cookidoo entry is 3 actions per step

This template's output is structured for the actual Cookidoo MyRecipes app, not for one-shot pasting. Each step has THREE separate UI actions you perform in this exact order:

🅰 **TYPE** the prose into the "Describe step" text field. Plain language. Ingredients by name only — never with quantities (those live in the Ingredients section). May include a bold setting inline like `**5 min/Varoma/vel 1**` for visual context, but the chip itself comes from action 🅱, not the typed text.

🅱 **TAP the fan icon** (windmill-shaped — opens "Add setting" modal) → Manual tab → punch in Time, Temperature, Speed → green check. Skip entirely if the step has no Thermomix action.

🅲 **TAP the scale icon** (dumbbell-shaped — opens "Ingredients" modal) → Linked tab → check the boxes for ingredients used in this step → green check. Skip if no ingredients from the panel are used.

Then tap the green check at the bottom of the step to confirm. Tap "+" to add the next step.

**The v0.1.0 failure mode this fixes:** people pasted the entire markdown block (prose + "Vincular ingredientes:" + "Manual:") into one text field. The asterisks rendered as bold inline, but no setting chip appeared in guided cooking — chips only come from the fan icon's Manual tab. Ingredients weren't linked. "Vincular ingredientes:" and "Manual:" showed as literal text. Quantities pasted into step text caused duplication artifacts. Don't repeat that.

**Labels in this output are display-only markers.** "TYPE", "TAP the fan icon", "TAP the scale icon" are instructions to YOU. Never type those words into Cookidoo.

---

## Top-of-recipe entry order (do these in order to minimize re-edits)

1. Title
2. Description (the short aspirational one — 1-2 sentences, no yield, no technique explanation)
3. Preparation time
4. Total time
5. Portions
6. Difficulty
7. Devices & Accessories (add Mariposa via Edit only if a step uses butterfly — rare for savory)
8. Useful Items
9. Ingredients (one row at a time. Quantity + unit + name. Prep notes go after "/" on the second line of the row.)
10. Preparation steps (each step is the 3 actions above — Type / Fan / Scale)
11. Tips (one tip per entry — tap "+" between each one. Never paste a paragraph of dashes.)
12. Save

---

## When to reach for which mode

| Phase | Mode / setting | Why |
|---|---|---|
| Grating cheese, chopping nuts, breadcrumbs | **4-8 seg/vel 5-7** | Quick pulse, no temperature |
| Mincing aromatics (onion, garlic, peppers) | **3-5 seg/vel 5** | Fine dice without puréeing |
| Sautéing aromatics | **5-7 min/Varoma/vel 1** or **Browning mode** | Varoma evaporates moisture; Browning sears hotter |
| Browning ground meat | **Browning mode** then break up at **vel 2 reverse, 3-5 min/Varoma** | Browning hits ~160°C, real Maillard |
| Blending sauce base | **15-30 seg/vel 7-10** | Smooth purée |
| Simmering with proteins | **15-25 min/Varoma/vel 1 reverse** | Reverse keeps chunks intact |
| Boiling pasta, grains, legumes in liquid | **X min/100°C/vel 1 reverse** | 100°C is the standard simmer |
| Steaming a side in Varoma basket | Set Varoma on top during main's cook | Parallel cooking, no extra step |
| Pressure-cooking dried beans, tough cuts | **Rice Cooker mode** | TM7's only pressure analog |
| Final shred / blend / emulsify | **30 seg/vel 3-4 reverse** | Gentle, keeps shreds intact |
| Plating, garnishing, resting | No machine setting | Step still has its own slot |

Notes:
- Browning mode is louder and dryer than Varoma. Use it when you want sear marks and fond, not when you want gentle softening.
- Varoma temperature is roughly 120°C of steam at the surface but the contents inside the jug behave like 100°C boiling liquid. It's the workhorse setting for most braises.
- Reverse direction is described in step text ("en sentido inverso") — there's no toggle in the editor.

---

## Template (copy below, replace placeholders, delete bracketed instructions)

# [Recipe title]

[1-2 sentence intro for the markdown file, e.g. "Receta en estilo Vorwerk oficial, lista para cargar en Cookidoo MyRecipes en Thermomix TM7."]

---

## Campos generales

| Campo | Valor |
|---|---|
| **Título** | [Recipe title] |
| **Descripción** | [1-2 sentences. Sells the dish. Origin or technique cue allowed. No technique explanations. No yield. Example: "Pollo deshebrado en salsa de jitomate y chipotle. El relleno clásico de tacos de la Ciudad de México, listo en 30 minutos en la Thermomix."] |
| **Tiempo de preparación** | [e.g. 15 min] |
| **Tiempo total** | [e.g. 45 min — include simmer + any resting] |
| **Porciones** | [e.g. 4] |
| **Dificultad** | [Fácil / Media / Alta] |

---

## Devices & Accessories
- Thermomix TM7
- [Mariposa — only if step uses butterfly, rare for savory]
- [Varoma — only if you steam a side]
- [Cestillo — only if you cook grains/legumes inside the jug]
- [Espátula Thermomix]

## Useful Items
- [Cacerolita pequeña — only if any off-Thermomix step]
- [Sartén — only if you sear separately before adding to jug]
- [Bol grande para reservar]
- [Bol mediano]
- [Tabla y cuchillo]
- [Pinzas o 2 tenedores — for shredding]
- [Recipiente final / fuente de servicio]

---

## Ingredientes

Cada línea = una fila en Cookidoo. El `/` separa el ingrediente de su nota de preparación.

[Group by phase in your head: aromatics, base/sauce, protein, simmer, finish. List in cooking order. Format: `[quantity] [unit] de [name] / [prep note]`.]

1. [50 g de queso parmesano / en trozos]
2. [1 cebolla blanca mediana / pelada y en cuartos]
3. [3 dientes de ajo / pelados]
4. [30 g de aceite de oliva]
5. [400 g de jitomate guaje / en cuartos]
6. [2 chiles chipotles en adobo / con su salsa]
7. [500 g de [protein] / [prep — deshebrado, en cubos, molido]]
8. [1 cdita de comino molido]
9. [1 cdita de orégano seco]
10. [1 cdita de sal]
11. [½ cdita de pimienta negra molida]
12. [200 g de caldo de pollo / o agua]
13. [Cilantro fresco / hojas, para terminar]
14. [Cebolla morada / en pluma fina, para terminar]
15. [Limón / en gajos, para servir]

[If using a Varoma side dish, list those ingredients in a separate block:]

**Para el acompañamiento en Varoma:**

16. [300 g de papas / peladas y en rodajas de 1 cm]
17. [200 g de zanahoria / pelada y en bastones]
18. [1 cdita de sal]

---

## Preparación

Each step below is THREE UI actions in Cookidoo: TYPE prose, TAP the fan icon (settings), TAP the scale icon (linked ingredients). Skip 🅱 or 🅲 when noted. Spanish + English shown in parallel for the first few steps as reference.

### Step 1 — Grate cheese

🅰 **TYPE** this into "Describe step":
> Coloque el queso en el vaso, ralle **8 seg/vel 8**. Transfiera a un bol y reserve. Lave y seque el vaso.

> (EN) Place the cheese in the jug, grate **8 sec/speed 8**. Transfer to a bowl and reserve. Wash and dry the jug.

🅱 **TAP the fan icon** → Manual tab → Time: **0** min **8** sec / Temperature: **OFF** / Speed: **8** → green check

🅲 **TAP the scale icon** → Linked tab → check **queso parmesano** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

[If no cheese or hard ingredient, skip Step 1 and renumber. Common Step 1 alternatives: toasting spices, frying breadcrumbs, charring chiles — same 3-action pattern.]

---

### Step 2 — Mince aromatics

🅰 **TYPE** this into "Describe step":
> Coloque la cebolla y el ajo en el vaso, pique **4 seg/vel 5**. Baje los restos con la espátula.

> (EN) Place the onion and garlic in the jug, chop **4 sec/speed 5**. Scrape down with the spatula.

🅱 **TAP the fan icon** → Manual tab → Time: **0** min **4** sec / Temperature: **OFF** / Speed: **5** → green check

🅲 **TAP the scale icon** → Linked tab → check **cebolla blanca** + **ajo** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 3 — Sauté aromatics (Varoma)

🅰 **TYPE** this into "Describe step":
> Añada el aceite, sofría **5 min/Varoma/vel 1**.

> (EN) Add the oil, sauté **5 min/Varoma/speed 1**.

🅱 **TAP the fan icon** → Manual tab → Time: **5** min **0** sec / Temperature: **Varoma** / Speed: **1** → green check

🅲 **TAP the scale icon** → Linked tab → check **aceite de oliva** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

**Variant — Browning mode for high-heat sear (ground beef, browning chunks):**

🅰 **TYPE**:
> Añada la carne molida, dore en **Browning mode** hasta cambiar de color, aproximadamente 6 min. Rompa los grumos con la espátula a mitad del tiempo.

🅱 **TAP the fan icon** → Manual tab → select **Browning mode** → green check
(Browning mode has no time/speed inputs — it runs until you stop it.)

🅲 **TAP the scale icon** → Linked tab → check **carne molida** → green check

---

### Step 4 — Build the tomato/sauce base

🅰 **TYPE** this into "Describe step":
> Añada el jitomate y los chipotles, triture **15 seg/vel 7**. Baje los restos con la espátula.

🅱 **TAP the fan icon** → Manual tab → Time: **0** min **15** sec / Temperature: **OFF** / Speed: **7** → green check

🅲 **TAP the scale icon** → Linked tab → check **jitomate guaje** + **chiles chipotles en adobo** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 5 — Add protein + spices + long simmer (with optional Varoma side)

🅰 **TYPE** this into "Describe step":
> Añada el pollo, el comino, el orégano, la sal, la pimienta y el caldo. Coloque el Varoma sobre el vaso con las papas y zanahorias salteadas con sal en el cestillo. Cocine **20 min/Varoma/vel 1 en sentido inverso**.

(If you're skipping the Varoma side, drop the middle sentence: "Añada el pollo, el comino, el orégano, la sal, la pimienta y el caldo. Cocine **20 min/Varoma/vel 1 en sentido inverso**.")

🅱 **TAP the fan icon** → Manual tab → Time: **20** min **0** sec / Temperature: **Varoma** / Speed: **1** → green check
(Reverse direction is described in the prose — there's no toggle in the editor.)

🅲 **TAP the scale icon** → Linked tab → check **pollo** + **comino** + **orégano** + **sal** + **pimienta** + **caldo de pollo** (+ **papas** + **zanahoria** + the sal for the Varoma if used) → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

**Variants for Step 5 depending on what you're cooking:**
- Ragù / Bolognese: 30-40 min/Varoma/vel 1 reverse
- Curry with raw chicken thighs: 18 min/Varoma/vel 1 reverse
- Stew with chunks of beef: 35 min/Varoma/vel 1 reverse, or 25 min in Rice Cooker mode
- Lentil dal with pre-soaked lentils: 25 min/100°C/vel 1 reverse — put soaked lentils in the cestillo inside the jug, sauce simmers around it
- Shakshuka: 8 min/100°C/vel 1, then crack eggs in next step at 6 min/100°C/vel soft-stir
- Rice or grain side cooked inside the jug (not Varoma): cestillo with grains submerged in sauce, 18 min/100°C/vel 1 reverse

For the cestillo-of-grains variant, the fan icon settings are: Time **18** min **0** sec / Temperature **100°C** / Speed **1**. The scale icon adds the grain (e.g. arroz) to the linked list.

---

### Step 6 — Shred / finish / reduce (pick one variant)

**Variant A — Shredded protein (tinga, ropa vieja, pulled pork in sauce):**

🅰 **TYPE**:
> Retire el Varoma y reserve el acompañamiento. Con dos tenedores o pinzas, deshebre el pollo directamente en el vaso. Mezcle **30 seg/vel 1 en sentido inverso** para integrar con la salsa.

🅱 **TAP the fan icon** → Manual tab → Time: **0** min **30** sec / Temperature: **OFF** / Speed: **1** → green check

🅲 **TAP the scale icon** → SKIP (no new ingredients in this step)

**Variant B — Smooth sauce (curry, butter chicken):**

🅰 **TYPE**:
> Triture la salsa **20 seg/vel 8**. Vuelva la proteína al vaso, mezcle **30 seg/vel 1 en sentido inverso**.

🅱 **TAP the fan icon** → Manual tab → Time: **0** min **20** sec / Temperature: **OFF** / Speed: **8** → green check
(If you want two settings here, split into two steps — one chip per step.)

🅲 **TAP the scale icon** → SKIP

**Variant C — Leave chunky (stew, ragù) and reduce without lid:**

🅰 **TYPE**:
> Sazone al gusto. Si la salsa está muy líquida, cocine sin cubilete **5 min/Varoma/vel 1** para reducir.

🅱 **TAP the fan icon** → Manual tab → Time: **5** min **0** sec / Temperature: **Varoma** / Speed: **1** → green check

🅲 **TAP the scale icon** → SKIP

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 7 — Plate and garnish

🅰 **TYPE** this into "Describe step":
> Sirva en platos hondos. Decore con cilantro y cebolla morada. Si usó Varoma, sirva el acompañamiento al costado. Acompañe con gajos de limón.

🅱 **TAP the fan icon** → SKIP (no Thermomix action — this is a plating step)

🅲 **TAP the scale icon** → Linked tab → check **cilantro fresco** + **cebolla morada** + **limón** (+ **papas** + **zanahoria** if used) → green check

✅ Tap green check to confirm. Recipe steps complete.

---

## Tips

Each bullet below is a SEPARATE Tip entry in Cookidoo. Tap "+" between each one. Never paste this whole block into a single Tips field — Cookidoo will show the dashes as literal text, not as a bulleted list.

- [Brand or sourcing recommendation, e.g. "Use jitomate guaje (Roma) — bola tomatoes are too watery and won't reduce."]
- [Spice level / heat note, e.g. "Two chipotles is medium heat. Use one for mild, three for hot. The adobo sauce carries more heat than the chile itself."]
- [Texture note, e.g. "Cook in reverse direction during the long simmer so the chicken stays in shreds. Forward direction will purée the protein into the sauce."]
- [Make-ahead, e.g. "Tastes better the next day. Refrigerate up to 4 days. Freezes well for up to 3 months."]
- [Reheating, e.g. "Reheat in the jug at 5 min/100°C/vel 1 reverse with a splash of water if it has thickened."]
- [Common failure mode, e.g. "If the sauce splits or looks oily, blend 10 seg/vel 5 to re-emulsify."]
- [Substitutions, e.g. "Beef chuck works in place of chicken thighs; increase cook time to 35 min."]
- [Serving suggestions, e.g. "Serve in warm corn tortillas with avocado, cotija, and a squeeze of lime. Also great over rice or in a torta."]
- [Optional Varoma side, e.g. "Add a Varoma basket of sliced potatoes and carrots in Step 5 — they finish in the same time as the chicken."]
- [Argentine vocabulary reminder if relevant: manteca (not mantequilla), crema de leche (not nata).]

---

## Notes for the author (delete this section before saving to MyRecipes)

- **Three actions per step. Always.** Type into the text field, tap the fan icon for settings, tap the scale icon for linked ingredients. Even if 🅱 or 🅲 is SKIP, write it as SKIP so the user knows you didn't forget.
- **Verb starter check:** Every prose block should open with one of these. Spanish: Sofría, Cocine, Pique, Triture, Sazone, Cubra, Hierva, Deshebre, Decore, Sirva, Coloque, Añada, Transfiera, Reserve, Lave, Retire, Mezcle, Vierta, Incorpore, Vuelque, Espolvoree, Caliente, Drene. English: Sauté, Cook, Chop, Blend, Season, Cover, Boil, Shred, Decorate, Serve, Place, Add, Transfer, Reserve, Wash, Remove, Mix, Pour, Incorporate, Return, Sprinkle, Heat, Drain.
- **Settings format inside prose:** `**[number] [unit]/[temp]/[speed]**`. Examples: `**4 seg/vel 5**`, `**20 min/Varoma/vel 1**`, `**Browning mode**`. The chip itself comes from the fan icon, not the bold text — the bold is visual context for the user reading the prose.
- **Temperature picker constraints:** Only OFF, 100°C, 105°C, 110°C, 120°C, 130°C, 140°C, 150°C, 160°C, 170°C, 175°C, 185°C, 195°C, 200°C, 205°C, 212°C, 220°C, Varoma. No sub-100°C settings. If a recipe calls for 80°C, either use 100°C and shorten time, or do that phase off-Thermomix.
- **Reverse direction** is in step text ("en sentido inverso" / "in reverse direction"), not a toggle.
- **One chip per step.** If you find yourself writing two different `**X min/Y/Z**` in one step, split into two steps — each one with its own Type / Fan / Scale.
- **Quantities live in ingredients, never in step prose.** Step text references ingredients by name ("la cebolla", "el pollo", "the chicken"). Never "300 g de pollo" inside a step — that's what caused the "vainillavainilla" duplication artifacts in v0.1.0.
- **Varoma parallel cooking:** the steam vegetables go in the basket on top of the jug while the main simmers below. List Varoma ingredients in their own block in the ingredients section. The step that turns Varoma on lives in the same step as the main's cook setting — don't make it a separate step.
- **Coaching belongs in tips, not steps.** "Watch the sauce so it doesn't burn" is a tip. The step just says what to set.
- **"TYPE", "TAP the fan icon", "TAP the scale icon" are display markers.** Never type those words into Cookidoo fields.
- **"Vincular ingredientes:" and "Manual:" are dead.** v0.1.0 used those labels and users pasted them verbatim into the step text field. They're gone in v0.2.0. The same information is now carried by the fan/scale icon actions.

---

## Common variants — copy-paste blocks (each in 3-action format)

### Browning mode for searing ground meat or chunks

🅰 **TYPE**:
> Añada la carne, dore en **Browning mode** hasta cambiar de color, aproximadamente 6 min. Rompa los grumos con la espátula a mitad del tiempo.

🅱 **TAP the fan icon** → Manual tab → select **Browning mode** → green check

🅲 **TAP the scale icon** → Linked tab → check **[meat]** → green check

### Rice Cooker mode for tough cuts or beans (TM7's pressure analog)

🅰 **TYPE**:
> Añada [el corte / las legumbres], el caldo y los aromáticos. Cocine en **Rice Cooker mode** hasta tierno (aproximadamente 25-40 min según el corte).

🅱 **TAP the fan icon** → Manual tab → select **Rice Cooker mode** → green check

🅲 **TAP the scale icon** → Linked tab → check **[corte o legumbres]** + **caldo** + **[aromáticos]** → green check

### Cestillo of pre-soaked grains inside the jug while sauce simmers around it

🅰 **TYPE**:
> Coloque el arroz remojado en el cestillo y póngalo dentro del vaso, sumergido en la salsa. Cocine **18 min/100°C/vel 1 en sentido inverso**.

🅱 **TAP the fan icon** → Manual tab → Time: **18** min **0** sec / Temperature: **100°C** / Speed: **1** → green check

🅲 **TAP the scale icon** → Linked tab → check **arroz** → green check

### Varoma side: steamed vegetables in parallel with the simmer

🅰 **TYPE**:
> Añada el [protein] y el caldo al vaso. Coloque el Varoma con las verduras salteadas con sal y aceite. Cocine **20 min/Varoma/vel 1 en sentido inverso**. Reserve el Varoma al terminar.

🅱 **TAP the fan icon** → Manual tab → Time: **20** min **0** sec / Temperature: **Varoma** / Speed: **1** → green check

🅲 **TAP the scale icon** → Linked tab → check **[protein]** + **caldo** + **[verduras del Varoma]** + **sal** + **aceite** → green check

### Reduce sauce without lid at the end

🅰 **TYPE**:
> Cocine sin cubilete **5 min/Varoma/vel 1** para reducir y concentrar.

🅱 **TAP the fan icon** → Manual tab → Time: **5** min **0** sec / Temperature: **Varoma** / Speed: **1** → green check

🅲 **TAP the scale icon** → SKIP

### Final emulsify / mount with butter or cream

🅰 **TYPE**:
> Retire del fuego. Añada la manteca, mezcle **20 seg/vel 3** hasta integrar.

🅱 **TAP the fan icon** → Manual tab → Time: **0** min **20** sec / Temperature: **OFF** / Speed: **3** → green check

🅲 **TAP the scale icon** → Linked tab → check **manteca** (or **crema de leche**) → green check

---

## Reference

For the full conventions and the author checklist, see `cookidoo-conventions.md`. For TM7 picker constraints, see `tm7-ui-constraints.md`. For the verb glossary, see `verb-glossary.md`. The canonical Vorwerk example (a dessert, not a savory main, but the structure is identical) is the Mousse de Dulce de Leche at `/Users/teddyfay/Desktop/Teddy Vault/991- outputs/2026.05.30.mousse-dulce-de-leche-pate-a-bombe.md`.
