# The 5-point halal ↔ haram scale

A single verdict on every response. Pick the **worst** applicable rating — one haram ingredient overrides a dozen halal ones.

| # | Label | Meaning |
|---|---|---|
| 1 | Halal (certified) | Product bears a mark from a whitelisted US/Canada certifier **and** the certifier's online directory currently lists this product/SKU as certified. |
| 2 | Likely halal (uncertified) | No certification, but every ingredient resolves to a halal ruling via the quick-ref or a whitelisted authority. Absence of certification is a caveat. |
| 3 | Unsure | At least one ingredient is ambiguous (mashbooh) or unresolved. The answer is genuinely not known. |
| 4 | Likely haram | No haram ingredient is explicitly listed, but strong contextual evidence points to one (e.g. uncertified meat, uncertified whey from a dairy with known animal rennet, cert that has been revoked). |
| 5 | Haram | An explicitly haram ingredient is present, or a once-certified product has had its certification revoked. |

## Worked examples

### Example A — Verdict 1
Image: jar of peanut butter with the IFANCA Crescent-M mark. Directory lookup on ifanca.org confirms the SKU is currently certified.
→ **1 / Halal (certified)**.

### Example B — Verdict 2
Text input: `"water, tomato concentrate, sugar, salt, onion powder, citric acid, natural flavors"`. Natural flavors is mashbooh in the quick-ref, so this is **not** a Verdict 2 — it's a Verdict 3. (Use this as a counter-example: "natural flavors" is a common trap that pushes an otherwise clean list out of Verdict 2.)

### Example C — Verdict 3
Text input: `"sugar, palm oil, mono and diglycerides, soy lecithin, vanilla"`. Mono/diglycerides and vanilla extract are both mashbooh in the quick-ref. Soy lecithin is halal. No cert.
→ **3 / Unsure** — ingredients could be halal, but source is not disclosed and not resolvable.

### Example D — Verdict 4
Image: a frozen chicken nuggets package with no halal certification mark and the ingredient panel lists "chicken" (source unspecified) plus natural flavors.
→ **4 / Likely haram** — meat without explicit halal/zabiha certification defaults to haram territory; the strict position does not treat uncertified meat as merely mashbooh.

### Example E — Verdict 5
Text input: `"gelatin (pork), sugar, corn syrup, artificial flavor"`.
→ **5 / Haram** — explicit pork gelatin.

### Example F — Cert revoked
A product image shows an old IFANCA mark, but the IFANCA directory no longer lists the product (cert expired / revoked).
→ **5 / Haram** — the mark is no longer valid; revoked certifications are treated as haram, not as "uncertified."

## Rule of thumb

- One confirmed haram ingredient → 5.
- Any unresolved/mashbooh ingredient → max of 3 (possibly 4 if other signals point worse).
- Missing cert alone is not sufficient to go below 2 if every ingredient is clearly halal.
- A verified live cert is always 1.
