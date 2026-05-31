# Mousse de Dulce de Leche — Canonical v0.2.0 Example

This is the reference example for the v0.2.0 output format. It shows how every recipe step is broken into **three discrete UI actions** the user performs in Cookidoo MyRecipes, in this exact order:

- 🅰 **TYPE** plain prose into the "Describe step" text field
- 🅱 **TAP the fan icon** (windmill-shaped, opens "Add setting" modal) → Manual tab → set Time / Temperature / Speed → green check to save
- 🅲 **TAP the scale icon** (dumbbell-shaped, opens "Ingredients" modal) → Linked tab → check the ingredients used in this step → green check to save

After all three actions, tap the green check at the bottom of the step to confirm, then tap "+" to add the next step.

If a step has no Thermomix action, 🅱 is SKIP. If a step uses no ingredients from the panel, 🅲 is SKIP. The prose typed in 🅰 references ingredients by **name only** — never with quantities. Quantities live in the Ingredients panel, which is what the scale icon links to.

This format replaces v0.1.0, where the entire step (prose + `*Vincular ingredientes:*` label + `*Manual:*` label) got pasted into one Describe step field as a wall of text — no chips, no linked ingredients, no guided cooking.

---

## Top-of-recipe entry order

Enter fields in Cookidoo MyRecipes in this order to minimize re-edits:

1. **Title**
2. **Description** (the short aspirational one)
3. **Preparation time**
4. **Total time**
5. **Portions**
6. **Difficulty**
7. **Devices & Accessories** (add Mariposa via Edit if not in the default device list)
8. **Useful Items**
9. **Ingredients** (each row separately, prep notes after "/")
10. **Preparation steps** (each step is the 3-action sequence below)
11. **Tips** (each tip entered as a SEPARATE entry via the "+" in the Tips section)
12. **Save**

---

## Recipe header

**Title:** Mousse de Dulce de Leche

**Description:** Mousse suave y aireada de dulce de leche argentino, montada con la técnica francesa de pâte à bombe. Sin gelatina. Perfecta para servir en copas.

**Preparation time:** 25 min
**Total time:** 4 h 25 min
**Portions:** 6
**Difficulty:** Media

**Devices & Accessories:** Thermomix TM7, Mariposa

**Useful Items:** Cacerolita pequeña, Termómetro de cocina, Bol grande, Bol mediano, Espátula de silicona, Film transparente, 6 copas

---

## Ingredients (enter each row separately)

1. 300 g de crema de leche 35% / muy fría
2. 1 cdita de extracto de vainilla
3. 100 g de azúcar
4. 35 g de agua
5. 4 yemas de huevo
6. 2 huevos
7. 1 pizca de sal fina
8. 320 g de dulce de leche / a temperatura ambiente
9. Sal en escamas / para terminar
10. 50 g de nueces o maní tostados / picados, para terminar

---

## Preparation steps

### Step 1 — Whip cream

🅰 **TYPE** this into "Describe step":
> Coloque la mariposa, la crema y la vainilla en el vaso, bata **1 min/vel 3.5** hasta picos suaves. Transfiera a un bol y refrigere. Retire la mariposa, lave y seque el vaso.

🅱 **TAP the fan icon** → Manual tab → Time: **1** min **0** sec / Temperature: **OFF** / Speed: **3.5** → green check

🅲 **TAP the scale icon** → Linked tab → check **crema de leche** + **extracto de vainilla** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 2 — Sugar syrup (off-Thermomix)

🅰 **TYPE** this into "Describe step":
> En una cacerolita aparte, hierva el azúcar y el agua hasta alcanzar **118 °C** (punto de bola blanda). Retire del fuego y mantenga tibio.

🅱 **TAP the fan icon** → SKIP (no Thermomix action)

🅲 **TAP the scale icon** → Linked tab → check **azúcar** + **agua** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 3 — Whip eggs

🅰 **TYPE** this into "Describe step":
> Coloque la mariposa, las yemas, los huevos y la sal en el vaso, bata **3 min/vel 4** hasta pálido y espumoso.

🅱 **TAP the fan icon** → Manual tab → Time: **3** min **0** sec / Temperature: **OFF** / Speed: **4** → green check

🅲 **TAP the scale icon** → Linked tab → check **yemas de huevo** + **huevos** + **sal fina** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 4 — Pâte à bombe

🅰 **TYPE** this into "Describe step":
> Sin detener el motor, retire el cubilete y vierta el almíbar caliente en hilo fino por el orificio de la tapa. Continúe batiendo **6 min/vel 4** hasta cinta. Transfiera a un bol grande. Retire la mariposa.

🅱 **TAP the fan icon** → Manual tab → Time: **6** min **0** sec / Temperature: **OFF** / Speed: **4** → green check

🅲 **TAP the scale icon** → SKIP (ingredients already linked in Step 3)

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 5 — Lighten dulce de leche

🅰 **TYPE** this into "Describe step":
> Ablande el dulce de leche en un bol mediano con espátula. Incorpore ¼ del pâte à bombe con movimientos envolventes.

🅱 **TAP the fan icon** → SKIP (no Thermomix action)

🅲 **TAP the scale icon** → Linked tab → check **dulce de leche** → green check

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 6 — Combine pâte à bombe + dulce de leche

🅰 **TYPE** this into "Describe step":
> Vuelque la mezcla de dulce de leche en el bol grande con el resto del pâte à bombe. Integre con espátula con movimientos envolventes.

🅱 **TAP the fan icon** → SKIP (no Thermomix action)

🅲 **TAP the scale icon** → SKIP (no new ingredients)

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 7 — Fold in cream

🅰 **TYPE** this into "Describe step":
> Incorpore la crema batida en 3 tandas, con movimientos envolventes, hasta homogeneizar.

🅱 **TAP the fan icon** → SKIP (no Thermomix action)

🅲 **TAP the scale icon** → SKIP (no new ingredients)

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 8 — Portion

🅰 **TYPE** this into "Describe step":
> Reparta en 6 copas. Cubra con film en contacto.

🅱 **TAP the fan icon** → SKIP (no Thermomix action)

🅲 **TAP the scale icon** → SKIP (no new ingredients)

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 9 — Chill

🅰 **TYPE** this into "Describe step":
> Refrigere **4 horas** mínimo, idealmente toda la noche.

🅱 **TAP the fan icon** → SKIP (no Thermomix action)

🅲 **TAP the scale icon** → SKIP (no new ingredients)

✅ Tap green check to confirm. Tap "+" to add the next step.

---

### Step 10 — Finish and serve

🅰 **TYPE** this into "Describe step":
> Decore con sal en escamas y nueces o maní tostados picados. Sirva.

🅱 **TAP the fan icon** → SKIP (no Thermomix action)

🅲 **TAP the scale icon** → Linked tab → check **sal en escamas** + **nueces o maní tostados** → green check

✅ Tap green check to confirm. This is the last step.

---

## Tips

**Enter each tip as a SEPARATE entry in Cookidoo's Tips section.** Tap the "+" inside the Tips section to add each one individually. Do NOT paste these as a single paragraph with `-` characters — Cookidoo will render dashes as plain text, not as a bulleted list.

- El almíbar a 118 °C es "punto de bola blanda": una gota en agua fría forma una bolita blanda.
- Mientras se cocina el almíbar, tenga la mariposa y los huevos listos en el vaso.
- Si el almíbar cristaliza al esperar, agregue un chorrito mínimo de agua caliente y revuelva suave.
- La crema debe estar bien fría. Pare apenas haga picos suaves, puede llegar antes del minuto.
- Sin gelatina queda suave estilo mousse au chocolat francesa. Se sirve en copa.
- Marcas argentinas: La Salamandra, Havanna, Chimbote.
- Variantes (paso 5): 1 cda de ron, 1 cdita de café instantáneo, o ralladura de naranja.

---

## What this example demonstrates

This recipe is the v0.2.0 reference for the patterns the builder must follow:

- **3-action UI flow per step.** Every step splits into 🅰 prose / 🅱 fan settings / 🅲 scale links. The user never pastes a single markdown block into one field. This is the core fix from v0.1.0 — the old format had users dumping `*Manual:* 1:00 / OFF / Vel 3.5` and `*Vincular ingredientes:* ...` as literal text into the Describe step field, which produced a wall of plain text with no machine-readable settings and no linked ingredients in guided cooking.

- **No quantities in step prose.** Step text says "la crema y la vainilla" — never "300 g de crema y 1 cdita de vainilla". Quantities live in the Ingredients panel. The scale icon link tells Cookidoo which row to pull the quantity from. Embedding quantities in prose caused duplication artifacts like "vainillavainilla" in v0.1.0.

- **Inline bold settings stay in prose, but the real chip comes from the fan icon.** "bata **1 min/vel 3.5**" appears in the typed prose so the human reader sees the setting in context. The actual guided-cooking chip is generated by the Manual dropdown in 🅱. The bold in prose is for humans; the chip is for the machine.

- **SKIP markers are explicit.** Steps without Thermomix action say "🅱 SKIP (no Thermomix action)". Steps without new ingredients say "🅲 SKIP (no new ingredients)". The user knows exactly when to skip a modal vs. when to open it.

- **Tips entered separately.** The Tips section reminder is explicit because v0.1.0 users were pasting the whole tip block as one paragraph with `-` characters, which Cookidoo renders as literal dashes instead of a list.

- **Top-of-recipe entry order.** The numbered checklist tells the user the exact sequence for entering fields. Devices & Accessories goes before Useful Items because adding Mariposa via Edit affects later step prose.

- **User calibration carried forward from v0.1.0.** Cream whipping defaults to **1 min / Vel 3.5 / OFF** on the TM7 with butterfly (Teddy's calibration), with the "watch through the lid, stop at soft peaks, can come earlier than the timer" guidance in tips. Argentine Spanish vocabulary throughout: manteca (not mantequilla), crema de leche (not nata), dulce de leche with Argentine brand suggestions (La Salamandra, Havanna, Chimbote).
