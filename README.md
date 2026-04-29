# Halal Checker — Claude Code Skill

A Claude Code skill that evaluates food products for halal compliance and returns a verdict on a 5-point scale.

## What is this?

This is a **Claude Code skill** — a packaged set of instructions and reference files that runs inside Claude Code. It is not a software application: there is no build step, no runtime, and no tests to run. You give it a product image or ingredient list; it analyzes the ingredients and certifications and returns a structured halal verdict.

## How to Use

1. Install [Claude Code](https://claude.ai/code) (CLI or desktop app).
2. Install the skill by pointing Claude Code to `halal-checker.skill`.
3. Send a message with a photo of a product label, a pasted ingredient list, or both, and ask "Is this halal?"

Claude Code will invoke the skill automatically whenever you share a food product image or ask about halal permissibility.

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
- A mandatory disclaimer appears on **every** response, verbatim.

## Repo Layout

```
halal-checker/              — skill source (what gets packaged)
  SKILL.md                  — decision procedure, output format, guardrails
  references/
    authorities-us-ca.md    — whitelisted certifier domains
    ingredient-quick-ref.md — fast-path halal/haram verdicts
    scale.md                — 5-point verdict scale definition
  evals/
    evals.json              — 6 evaluation scenarios
    sample_inputs/          — product images used by evals

halal-checker.skill         — packaged skill (ZIP, the distributable)
iteration-1/                — manual eval run outputs (with/without skill)
```

## Evals

Six scenarios are defined in `halal-checker/evals/evals.json`, covering certified products, explicit haram ingredients, ambiguous ingredients, unwhitelisted cert marks, brand-only queries, and blurry images. Sample product images are in `evals/sample_inputs/`. Run them manually by invoking the skill with each prompt and image and comparing the response against the `expected_output`. The `iteration-1/` folder has reference with-skill vs without-skill comparisons.

## Packaging the .skill File

> Do **not** use `Compress-Archive` — it writes Windows backslashes, which the skill loader rejects. Use the .NET API directly:

```powershell
Add-Type -Assembly System.IO.Compression.FileSystem
$zip = [System.IO.Compression.ZipFile]::Open("halal-checker.skill", 'Create')
$base = "$PWD\halal-checker"
@(
    "SKILL.md",
    "references\authorities-us-ca.md",
    "references\ingredient-quick-ref.md",
    "references\scale.md"
) | ForEach-Object {
    $entry = "halal-checker/" + $_.Replace("\", "/")
    [System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($zip, "$base\$_", $entry, 'Optimal') | Out-Null
}
$zip.Dispose()
```

Include only `SKILL.md` and `references/` — do not include `evals/` or `sample_inputs/`.

## License

MIT License — see [LICENSE](LICENSE)
