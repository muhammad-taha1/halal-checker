# Halal Checker — Claude Skill

A Claude skill that evaluates food products for halal compliance and returns a verdict on a 5-point scale.

> **Disclaimer:** This is a personal project and is not affiliated with or endorsed by any halal certification authority. It does not certify anything as halal. AI responses are based on publicly available information and may be incomplete or out of date — always read the label yourself, consult the manufacturer, or seek guidance from a trusted scholar or certifier. Use your own best judgement based on the skill's response.

## What is this?

This is a **Claude skill** — a packaged set of instructions and reference files that runs inside Claude. It works in **Claude web (claude.ai)** as well as Claude Code. You give it a product image or ingredient list; it analyzes the ingredients and certifications and returns a structured halal verdict.

## How to Install (Claude Web)

1. Go to [claude.ai](https://claude.ai) and open **Customize → Skills**.
2. Click **+**, then **+ Create skill**, then **Upload a skill**.
3. Upload `halal-checker.skill` (the `.skill` file is a standard ZIP).
4. The skill will appear in your Skills list — toggle it on.

Then start a conversation, share a photo of a product label or paste an ingredient list, and ask "Is this halal?" Claude will invoke the skill automatically.

> **Note:** "Code execution and file creation" must be enabled in your Claude settings for skills to work.

## How to Install (Claude Code)

1. Install [Claude Code](https://claude.ai/code) (CLI or desktop app).
2. Install the skill by pointing Claude Code to `halal-checker.skill`.
3. Send a message with a photo of a product label, a pasted ingredient list, or both, and ask "Is this halal?"

## How It Works

The skill runs a strict waterfall — it stops at the first conclusive step:

1. **Certification-logo short-circuit** — if a recognized cert mark is visible, fetch the certifier's live directory to verify. If confirmed → Verdict 1.
2. **Explicit haram check** — if any ingredient is categorically haram (pork, blood, alcohol, E120/cochineal, uncertified meat) → Verdict 5.
3. **Ambiguous-ingredient lookup** — source-dependent ingredients (mono/diglycerides, glycerin, natural flavors, gelatin, etc.) are checked against `ingredient-quick-ref.md` first, then against whitelisted E-code databases.
4. **Aggregate** — all clean → Verdict 2; any unresolved → Verdict 3; contextual evidence of haram → Verdict 4.

## Verdict Scale

| # | Label | Meaning |
|---|-------|---------|
| 1 | Halal (certified) | Cert mark visible **and** verified in certifier's live directory |
| 2 | Likely halal (uncertified) | All ingredients resolve to halal; no certification present |
| 3 | Unsure | At least one ingredient is ambiguous or unresolvable |
| 4 | Likely haram | Contextual evidence (e.g. uncertified meat, revoked cert) |
| 5 | Haram | Explicitly haram ingredient present or certification revoked |

## Key Guardrails

- Only **whitelisted certifier domains** may be fetched — no general web search.
- Logos are **not proof** — always verified against the certifier's live directory.
- Uncertified meat defaults to **Verdict 4**, not Verdict 3.
- **Strict alcohol position**: trace ethanol in flavor carriers is ruled haram. The skill does not branch by school of thought.



## License

MIT License — see [LICENSE](LICENSE)
