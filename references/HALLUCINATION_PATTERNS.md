# Hallucination Patterns — Self-Check During Writing

Every 5-6 paragraphs during Phase 4, pause and scan for these patterns. They are the most common failure modes of LLM-written academic text in combustion/energy domains.

---

## Pattern 1: Generic Author Names

**Indicator:** Bibliography entry has 4 authors with very common surnames and generic initials.

Generic examples:
- "Li Y, Zhang H, Chen X, Wang J"
- "Smith J, Johnson A, Williams M, Brown D"
- "Kim S, Park J, Lee H, Choi M"

Combustion-specific examples (fabricated sound-alikes):
- "Wang X, Liu H, Zhang Y, Chen J" (common Chinese surname pattern)
- "Mueller T, Schmidt K, Weber M, Becker S" (common German surname pattern in combustion groups)
- "Anderson R, Miller J, Taylor S, Wilson D" (common English surname pattern)

**Detection:** Are these 4 of the most common surnames? Do the initials look generic? Is this a paper where you looked up the title but never verified the authors?

**Fix:** Retrieve actual author list from Zotero metadata. Use verbatim from the `creators` array.

---

## Pattern 2: Suspicious Performance Numbers

**Indicator:** Performance numbers that are unusually round, suspiciously high, or not traceable to any source.

Generic examples:
- "Achieves accuracy of 95.0%" (exactly .0)
- "Improves by exactly 5% across all benchmarks" (too uniform)
- "Outperforms all baselines on every metric" (never true)

Combustion-specific examples:
- "Predicts ignition delay time within 5% for all fuels" (no model does this across all conditions)
- "Laminar burning velocity prediction error < 1 cm/s for all mixtures" (too uniform across φ range)
- "NOx prediction within 2 ppm across all operating conditions" (unrealistic at ppm level)

**Detection:** Terminates in .0%, uniformly good across all conditions, seems "impressive" but vague.

**Fix:** Retrieve actual numbers from the paper's abstract/results via Zotero fulltext. Use exact values.

---

## Pattern 3: Unverified Directional Claims

**Indicator:** Directional finding (higher/lower, better/worse, increased/decreased, promotes/inhibits) without source verification.

Combustion examples:
- "H2 addition **promotes** flame stability" — paper may show it **reduces** stability in some regimes
- "Higher pressure **decreases** ignition delay time" — true for some fuels, not all (NTC region can invert)
- "Exhaust gas recirculation **reduces** NOx formation" — direction is correct, but the magnitude may be wrong

**Detection:** Directional language in body sentence ≠ direction in source abstract.

**Fix:** Read the source paper's abstract. Verify direction. Cite verbatim: "Author et al. [N] found that H2 addition decreased flame stability at φ < 0.5 but increased it at φ ≥ 0.8."

---

## Pattern 4: Vendor-Style Citations

**Indicator:** Reference cited as peer-reviewed research but actually a company/institutional document.

Generic: "[Company Name]. [Product] Technical Report. 2024."

Combustion-specific:
- "ANSYS Fluent Theory Guide" cited as peer-reviewed research → cite the actual method papers instead
- "Siemens. STAR-CCM+ User Manual" → cite the original turbulence/combustion model papers
- "Reaction Design. CHEMKIN Theory Manual" → cite the original Kee et al. Sandia reports
- "NREL. [Fuel] Database" → cite the specific dataset publication

**Fix:** Search for the actual peer-reviewed publication. Software manuals are acceptable for implementation details but not for scientific claims.

---

## Pattern 5: Placeholder Strings

**Indicator:** `xxx`, `[TBD]`, `?`, `TODO`, `[ref]`, `[citation needed]`, `[N]` (without matching bibliography entry).

**Detection:** `grep -nE "xxx|\[TBD\]|\?|TODO|placeholder" manuscript_draft.md`

**Fix:** Resolve immediately. Never advance to the next section with a placeholder.

---

## Pattern 6: Fabricated Dataset or Method Names

**Indicator:** A dataset or method name that sounds plausible but doesn't exist.

Generic: "CardiacSeg-Net", "MedImageNet-1K"

Combustion-specific examples:
- "CombustionNet" or "FlameNet" — sounds like a real ML-for-combustion architecture; may not exist
- "HydrogenMech 2.0" — sounds like a real kinetic mechanism; verify — use actual mechanism names (AramcoMech, GRI-Mech, San Diego, CaltechMech, CRECK, FFCM, etc.)
- "JetSurf-X" — JetSurF exists (1.0, 2.0); "JetSurf-X" is fabricated
- "TurbulentCombustionDNS-1K" — sounds like a benchmark dataset; verify it exists

**Detection:** Name matches the pattern of real names but you did not verify it against Zotero.

**Fix:** Use the exact mechanism/dataset name from the verified paper. Never generate names.

---

## Pattern 7: Citation Drift (Body ↔ Bibliography Mismatch)

**Indicator:** Body says "Author A et al. [N] proposed..." but bibliography [N] is a different paper.

**Why:** Citation numbers shift during editing.

**Detection:** For each `[N]`: does bibliography entry [N] exist? Does its first author match the sentence?

**Fix:** Check each body citation against bibliography. Re-number systematically if drift is widespread.

---

## Pattern 8: Incorrect Formula Definitions

**Indicator:** Equation or metric definition that is slightly wrong.

Generic: Wrong normalization, missing term, incorrect subscript.

Combustion-specific:
- Progress variable definition: `c = (T - Tu)/(Tb - Tu)` — correct for adiabatic, not for non-adiabatic
- Mixture fraction definition: Z definition differs between Bilger, elemental, and simplified formulations
- Damköhler number: `Da = τ_turb / τ_chem` — but which τ_chem? IDT? Flame time?
- Karlovitz number: `Ka = (δL/ηK)^2` — correct; but `Ka = (u'/SL)^(3/2) (l/δL)^(-1/2)` is also used
- Equivalence ratio: `φ = (F/A)/(F/A)_st` — mass-based; sometimes mole-based; must be explicit
- Heat release rate: must specify whether per unit volume (W/m³) or integrated (W)

**Fix:** Verify against standard references (Poinsot & Veynante, Turns, Law, Warnatz). Specify which definition you are using.

---

## Pattern 9: LLM-Tone Hedging Phrases

**Indicator:** Sentences padded with hedging that weakens the claim without adding information.

Phrases to flag (AI-detector top features):
- "has shown promising results"
- "may suggest that" / "may offer significant advantages"
- "interestingly" / "it is worth noting that" / "notably"
- "in recent years, there has been growing interest in"
- "demonstrates the effectiveness of"
- "plays a crucial role in" / "has been widely adopted"
- "continues to be an active area of research"
- "has garnered significant attention"
- "paves the way for" / "opens new avenues for"
- "revolutionized the field"
- "transformative" / "breakthrough" / "unprecedented" / "remarkable"

**Frequency threshold (from paper-audit PRE_SUBMISSION_RULES):**
- 0-2 occurrences = Minor (acceptable, but flag)
- 3+ occurrences = **Major quality issue** — must fix before delivery

**Detection:** Grep for these phrases. Count occurrences.

**Fix:** Replace with calibrated language ("demonstrates" if ≥2 independent groups confirm, "reports" if single-source) or remove padding entirely.

---

## Pattern 10: Domain Terminology Drift

**Indicator:** Using an imprecise synonym for a well-defined term in the author's field.

**Detection:** Cross-check terminology against:
1. The author's terminology preferences in `manuscript-info.md` (highest priority)
2. The template papers' usage in PARADIGM.md (stylistic anchor)
3. The verified references — how do the papers in the reference library use these terms?

**Fix:** Use the exact, precise term as used in the author's field. When the author has specified terminology preferences, those are definitive. Otherwise, follow the dominant usage in the reference literature. Never interchange terms with specific technical definitions for vague synonyms.

---

## Self-Check Cadence

```
Write 5-6 paragraphs
  ↓
Run the 10-pattern scan (check all patterns)
  ↓
Fix any flagged issues immediately
  ↓
Continue writing
```

**Full-paper scan**: Run a complete scan before declaring Phase 4 complete. Pay special attention to Pattern 9 (frequency threshold: count all LLM-tone phrases across the full manuscript) and Pattern 10 (combustion terminology drift).

---

## Pattern Mitigation During Phase 5 (Quality Gate)

In Phase 5, the multi-perspective self-review should specifically hunt for:
- **Claims & Evidence perspective**: Patterns 2, 3, 6, 8
- **Citation Integrity perspective**: Patterns 1, 4, 5, 7
- **Domain & Terminology perspective**: Pattern 10
- **Structure & Flow perspective**: Pattern 9

Two or more perspectives independently flagging the same instance = hard fix.
