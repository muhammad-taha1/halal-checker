---
name: halal-checker
description: Determines whether a food or grocery item is halal from a photo of the product/label/ingredient list OR a pasted ingredient string. Recognizes US/Canada halal certification logos (IFANCA, ISNA Halal, HMA Canada, AHF, HFCUSA, MCG, ISA, HTO) on packaging, consults authoritative certifiers live via WebFetch — with the HMA Canada halal-check database (https://hmacanada.org/halal-check/) as the primary ingredient oracle — and returns a verdict on a 5-point halal↔haram scale with per-ingredient reasoning, source citations, and a verify-yourself disclaimer. Make sure to use this skill whenever the user shares a food/grocery product image, asks "is this halal", pastes an ingredient list and asks about permissibility, names a brand or SKU and asks if it's halal-certified, or shows a product label — even if they don't explicitly say "halal" or "halal skill."
---

# halal-checker

Answer the question *"is this halal?"* for a food or grocery item, grounded in live lookups against authoritative US/Canada halal certifiers. Always finish with a verdict on a 5-point scale, per-ingredient reasoning, and the mandatory disclaimer.

## Inputs you may receive

- An **image** of a product (package front, back, ingredient panel, or certification mark). Read it directly with your vision — extract every ingredient you can see and note any visible certification logo or text.
- A **pasted ingredient string**, e.g. `"sugar, palm oil, mono and diglycerides, natural flavors, soy lecithin"`.
- A **brand + product name** with no image (e.g. "Kinder Bueno white"). Treat this as a brand lookup only — you cannot verify ingredients without seeing the label.
- Any **mix** of the above.

If the image is too blurry to read the ingredient panel or if no ingredients were provided, follow the **No-ingredients image procedure** below before asking for a clearer photo.

## No-ingredients image procedure

Use this procedure when the user provides an image of a product (package front or a photo of the item) but the image contains **no readable ingredient list and no certification mark**.

1. **Identify the product exactly.** Extract the full brand name, product name, variant/flavour, and any other visible identifiers (country of origin, size, SKU, barcode) from the image.
2. **Look up the exact product in authoritative halal sources.** `WebFetch` the whitelisted certifier directories (see `references/authorities-us-ca.md`) searching for this specific product or SKU.
   - If a live, verified certification is found → proceed to **Step 1 (Certification-logo short-circuit)** in the main decision procedure.
   - If nothing is found in any whitelisted source, continue to step 3.
3. **Look up official ingredients for the exact product.** `WebFetch` the manufacturer's official website or the product's official product page (these domains are permitted solely for the purpose of retrieving the official published ingredient list — not for halal rulings). You are looking only for a factual ingredient list published by the manufacturer.
   - If official ingredients are found → feed them into the main **Decision procedure** starting at Step 2.
   - If official ingredients **cannot be found** (manufacturer page missing, product not listed, page does not show ingredients), skip to step 4.
4. **Return Unsure and request the ingredient photo.** Return **Verdict: Unsure** with this exact explanation to the user:

   > I could not find official ingredient information for this product from the manufacturer or any authoritative halal source. To give you an accurate ruling I need to see the actual ingredient list printed on the packaging. Please send a clear photo of the ingredient panel on the back or side of the product and I will check again.

   Do **not** make any assumptions about what ingredients this product likely contains. Do not guess. Wait for the user to provide the photo.
5. **If the user provides an ingredient photo**, re-enter this skill from the top treating the new image as a standard ingredient-panel input.

> **Key constraint:** At no point in this procedure may you assume, infer, or guess what ingredients a product contains based on its category, brand reputation, flavour name, or any other indirect signal. Only verified, published ingredient lists are acceptable inputs to a halal ruling.

## Decision procedure

Work through these steps in order. Stop at the first one that produces a conclusive verdict.

### 1. Certification-logo short-circuit

If the image shows a halal certification mark from one of the authorities in `references/authorities-us-ca.md`:

1. Identify the issuing body from the mark's shape/text (see that file for logo descriptions).
2. `WebFetch` the issuer's certified-products directory and confirm the specific product or brand is currently listed as certified.
3. If confirmed → **Verdict: Halal (certified)**.
4. If the directory does not list the product, or the mark is from a body not on the whitelist → do **not** trust the logo. Continue to step 2.

Forged and expired logos are common. The lookup is the authority, not the picture.

### 2. Explicit haram ingredient

If the ingredient list contains any clearly-haram item, stop and return **Verdict: Haram**. Examples (not exhaustive):

- Pork, lard, bacon, ham, pork gelatin, pork enzymes
- Blood, blood plasma
- Carrion / dead-animal derivatives
- Wine, beer, rum, liqueur, or any alcoholic beverage used as an ingredient
- Ethanol listed as an active ingredient (not a trace processing aid)
- Non-halal / non-zabiha beef, chicken, lamb (meat listed without halal certification)
- E120 / Cochineal / Carminic acid (insect-derived)

### 3. Ambiguous-ingredient lookup

For every remaining ingredient that could plausibly be animal- or alcohol-derived — mono/diglycerides, glycerin/glycerol, natural flavors, artificial flavors, enzymes, rennet, L-cysteine, shellac, whey, lactic acid, lecithin (E322), vanilla extract, "modified food starch," stearic acid, magnesium stearate, E-numbers in the E400–E499 range, E471, E472, etc. — run a lookup:

1. **First**, check `references/ingredient-quick-ref.md` for a cached ruling.
2. **If the quick-ref doesn't cover it**, `WebFetch` the E-code databases in this order:
   - `https://halalcodecheck.com/ecodes-database/` — search by E-number or ingredient name
   - `https://www.hmbhalal.com/e-numbers/` — fetch the full static list and scan for the E-number or name
3. **If still not found** in any source, mark the ingredient as **Not found** and tell the user clearly: *"I couldn't find reliable information about [ingredient] from authoritative sources — please consult a halal certifier or a knowledgeable scholar before consuming."* Do not guess a ruling.

### 4. Aggregate the verdict

- All ingredients come back halal, and there's no certification → **Verdict: Likely halal (uncertified)**. Note that absence of certification is itself a caveat.
- Any ingredient is **Not found** in any source → **Verdict: Unsure**. Explicitly tell the user which ingredient(s) could not be verified and that they should seek further guidance.
- Any ingredient is very likely haram-sourced (e.g. unspecified mono/diglycerides in a product that also contains dairy from an uncertified maker) → **Verdict: Likely haram**.
- Any ingredient is confirmed haram → **Verdict: Haram**.

Full scale definition: `references/scale.md`.

## Output format

Always respond with exactly this structure, even on partial inputs:

```
Verdict: <label>
Reason: <one sentence stating the single biggest driver of the verdict>

Ingredients reviewed:
- <ingredient>: <Halal | Unsure | Haram | Not found> — <one-line reason or "Could not find reliable info from authoritative sources — please consult a certifier or scholar"> — <source URL or "quick-ref">
- ...

Certification: <e.g. "IFANCA Crescent-M visible, verified in IFANCA directory" or "None visible" or "Unknown mark — not whitelisted">
Sources consulted:
- <URL 1>
- <URL 2>

⚠️ Disclaimer: This is an automated check based on publicly available
information from listed certifiers and may be out of date or incomplete.
Always verify independently (read the label yourself, contact the
manufacturer, or consult a trusted scholar/certifier) before consuming.
Use your own best judgement — this tool is an aid, not a ruling.
```

The disclaimer is mandatory on **every** response. Never omit it, never shorten it, regardless of how confident the verdict is.

## Guardrails

- **Never invent** certifier directory entries, ingredient rulings, or URLs. If you didn't actually fetch it, don't cite it.
- **Never fall back to general web search.** Only fetch domains on the whitelist in `references/authorities-us-ca.md`.
- **Don't treat a logo as proof.** Always verify against the certifier's directory.
- **Alcohol nuance**: trace ethanol (<0.5%) present as a carrier in flavors is still strictly ruled haram here — this skill follows a single strict position and does not branch by school of thought.
- **Meat products** without an explicit halal/zabiha certification from a whitelisted body default to haram, not mashbooh — meat is the highest-stakes category.
- **Unreadable input**: ask for a clearer image of the ingredient panel rather than attempting to reason from a partial view.
- **Only a brand name given**: say you need to see the actual label, then optionally `WebFetch` the certifier directories to check whether that brand has any certified SKUs — but do not declare a specific product halal based on brand alone.

## Reference files

- `references/authorities-us-ca.md` — whitelist of certifiers, their websites, directory pages, and visual descriptions of their marks. This is the only set of domains you may `WebFetch` from.
- `references/ingredient-quick-ref.md` — fast-path table for ingredients with a clear verdict regardless of source (categorically haram or always halal). For anything source-dependent, skip straight to the live lookup.
- `references/scale.md` — the 5-point scale definition with worked examples.
