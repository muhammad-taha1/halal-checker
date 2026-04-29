# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code **skill** that answers "is this halal?" for food products. It is not a software application — there is no build step, no runtime, and no tests to run. The skill runs inside Claude Code when invoked.

## Repo layout

```
halal-checker/          — the skill source (what gets packaged)
  SKILL.md              — skill definition: decision procedure, output format, guardrails
  references/
    authorities-us-ca.md    — whitelisted domains the skill may WebFetch from
    ingredient-quick-ref.md — fast-path verdicts (no lookup needed)
    scale.md                — 5-point halal ↔ haram verdict scale definition

halal-checker.skill     — ZIP of halal-checker/ renamed to .skill (the distributable)

halal-checker/evals/
  evals.json            — 6 eval scenarios with prompts and expected outputs
  sample_inputs/        — product images used by evals

iteration-1/            — manual eval run outputs (with_skill / without_skill comparisons)
```

## Decision logic (how the skill works)

The skill works through a strict waterfall — stop at the first conclusive step:

1. **Certification-logo short-circuit** — if a whitelisted cert mark is visible, fetch the certifier's directory to confirm. If confirmed → Verdict 1 (Halal certified).
2. **Explicit haram check** — if any ingredient is categorically haram (pork, blood, alcohol beverage, E120/cochineal, uncertified meat), stop → Verdict 5.
3. **Ambiguous-ingredient lookup** — for source-dependent ingredients (mono/diglycerides, glycerin, natural flavors, lecithin, gelatin, vanilla, enzymes, etc.): check `ingredient-quick-ref.md` first; if not there, fetch the E-code databases in `authorities-us-ca.md`.
4. **Aggregate** — all clean → Verdict 2; any unresolved → Verdict 3; contextually haram → Verdict 4.

## Key constraints to preserve

- **Only whitelisted domains** may be WebFetched. The whitelist is in `references/authorities-us-ca.md`. No general web search.
- **Logos are not proof** — always verify against the certifier's live directory.
- **Uncertified meat defaults to Verdict 4 (Likely haram)**, not Verdict 3 (Unsure).
- **Alcohol (strict position)**: even trace ethanol in flavor carriers is ruled haram here. The skill does not branch by school of thought.
- The mandatory disclaimer must appear on every response, verbatim, never shortened.

## Quick-ref philosophy

`ingredient-quick-ref.md` covers only ingredients with a verdict that is the same regardless of source or brand:
- **Haram table**: categorically haram items (pork derivatives, blood, alcohol beverages, E120/cochineal).
- **Halal table**: commonly-questioned synthetic/fermentation ingredients that are always halal.
- **No mushbooh/doubtful table** — source-dependent ingredients are not listed; they fall through to live lookup.

## Packaging the .skill file

The `.skill` file is a ZIP with forward-slash path separators (ZIP spec). Do **not** use `Compress-Archive` — it writes Windows backslashes which the skill loader rejects as invalid path characters. Use the .NET API directly:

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

## Evals

Eval scenarios are defined in `halal-checker/evals/evals.json`. Each entry has a natural-language `prompt`, `expected_output` description, and optional image `files`. Run them manually by invoking the skill with those inputs and comparing the response against the expected output. The `iteration-1/` folder has example with/without-skill response comparisons.
