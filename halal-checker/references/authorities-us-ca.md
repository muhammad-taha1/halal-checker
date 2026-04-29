# Whitelisted US / Canada halal authorities

These are the **only** domains the skill may `WebFetch` from. If an ingredient or product cannot be resolved against this list, mark it unresolved.

Each entry: name → region → primary domain → directory / lookup URL → visual description of the certification mark (for logo matching on product images).

## Certifiers — Canada

### Halal Monitoring Authority (HMA) — Canada
- Domain: `hmacanada.org`
- **Product status lookup: https://hmacanada.org/halal-check/** — browse by product category (Dairy, Baked Goods, Snacks, Frozen Foods, Beverages, Condiments, etc.) to find whether a specific product is Certified, Approved, or Not Approved.
- **Important limitations**: This is a product-level status list, not an ingredient oracle. You cannot query it by ingredient name. It uses a Lacto-Ovo Vegetarian criterion (no pork, alcohol not an active ingredient, or already certified by an HMA-recognized agency) — this is not identical to a full halal fiqh analysis. Use it to check whether a whole product has been reviewed, not to rule on individual ingredients.
- Certification mark: circular seal with "HMA" and Arabic حلال, typically green.

## Certifiers — US

### IFANCA — Islamic Food and Nutrition Council of America
- Domain: `ifanca.org`
- Certified products directory: `https://ifanca.org/halal-consumer/halal-certified-products/`
- Certification mark: the **Crescent-M** — a stylized crescent moon with an "M" inside. Usually printed in black or green on packaging.

## E-code / ingredient-additive references

### HalalCodeCheck — E-codes Database
- Domain: `halalcodecheck.com`
- URL: `https://halalcodecheck.com/ecodes-database/`
- 374 E-codes with Halal / Haram / Mushbooh rulings and descriptions. Has name-search functionality (search by E-number or common ingredient name). Use this to look up any food additive by its E-number or name.
- Not a certifier; does not issue marks.

### HMB Halal — E-numbers Reference
- Domain: `hmbhalal.com`
- URL: `https://www.hmbhalal.com/e-numbers/`
- Static single-page list of E-codes grouped into Halal, Mushbooh, and Haraam sections. Useful as a fallback when a direct lookup is needed — the full list is accessible in one fetch.
- Not a certifier; does not issue marks.

## Lookup order

**For product/brand certification:**
1. `hmacanada.org/halal-check/` — browse category to find the specific product's status
2. `ifanca.org/halal-consumer/halal-certified-products/` — check if brand is IFANCA certified

**For ambiguous ingredients / E-codes** (after quick-ref misses):
1. `halalcodecheck.com/ecodes-database/` — search by E-number or ingredient name
2. `hmbhalal.com/e-numbers/` — fetch full list and scan for the E-number or name

If not found in any source, mark as **Not found** and instruct the user to contact a halal certifier or scholar directly.

Do **not** fall back to general web search outside this list.
