# Quality Checklist — Full-Length Research Article

Run this complete checklist before delivering the manuscript. Every item must be checked.

---

## Phase 5a: Automated Checks (Script-Level)

Run these deterministic checks first:

- [ ] **No placeholder DOIs**: `grep -nE "xxx|\[TBD\]|\?" manuscript_draft.md` → 0 hits
- [ ] **No placeholder text**: `grep -nE "TODO|\[ref\]|\[citation needed\]" manuscript_draft.md` → 0 hits
- [ ] **No numbered headings** (if PARADIGM.md forbids): `grep -nE "^#{1,3} [0-9]+\." manuscript_draft.md` → 0 hits
- [ ] **LLM-tone phrase count**: Grep for all phrases in HALLUCINATION_PATTERNS.md Pattern 9; count total → <3 required
- [ ] **LaTeX compiles without errors** (if applicable): `pdflatex` → `biber` → `pdflatex` ×2 → 0 errors
- [ ] **Section completeness**: All sections from IMPLEMENTATION_PLAN.md present in manuscript

---

## Phase 5b: Multi-Perspective Self-Review

Run a 4-perspective audit. Each perspective produces findings independently, then synthesize.

### Perspective 1: Structure & Flow

- [ ] Abstract follows 5-element structure: Background → Objective → Methods → Results → Conclusion
- [ ] Abstract contains at least one quantitative finding (no "data-free" abstract)
- [ ] Introduction starts broad (domain significance), narrows to specific problem
- [ ] Introduction §1.2 (Literature Review and Problem Positioning) discusses prior work by approach group with comparative language — NOT a laundry list
- [ ] Research gap is explicitly and specifically identified in Introduction
- [ ] Contributions stated explicitly and match the claimed innovation points from manuscript-info.md
- [ ] Conclusion mirrors contributions stated in Introduction
- [ ] Every section has a clear transition into the next
- [ ] No section is shorter than 2 paragraphs (under-developed)
- [ ] Cross-references to sections, figures, and tables are correct
- [ ] The narrative arc: problem → approach → evidence → significance is clear

### Perspective 2: Citation Integrity

- [ ] Every `[N]` in body has a corresponding bibliography entry [N]
- [ ] Every bibliography entry has: full author list (first author verbatim from Zotero), title, journal/venue, year, DOI (or PMID/arXiv ID)
- [ ] No placeholder DOIs
- [ ] First and last authors verified against Zotero metadata (Rule 2)
- [ ] No generic 4-author patterns
- [ ] Body citations reconciled: author names in sentences match bibliography first authors (Rule 3)
- [ ] Directional claims in body match source direction (Rule 4) — spot-check 5 random directional claims
- [ ] Every reference traceable to a Zotero item (Rule 5)
- [ ] No vendor white papers cited as peer-reviewed research
- [ ] Citation density: 1.5-2.5 citations per paragraph typical
- [ ] No citation stacking (max 2 clustered citations without discussion per sentence)

### Perspective 3: Claims & Evidence

- [ ] Innovation points clearly articulated and supported by evidence
- [ ] Every factual claim (especially quantitative) has a citation
- [ ] No uncited claims
- [ ] All performance numbers traceable to source papers — spot-check 5 random numbers
- [ ] Methodology contains sufficient detail for reproducibility
- [ ] Baselines fairly described (no straw-man characterization)
- [ ] Limitations honestly acknowledged
- [ ] Negative/null results reported if relevant (no cherry-picking)
- [ ] Contradictory evidence acknowledged and discussed
- [ ] Operating conditions fully specified (key parameters per reference literature and author domain)
- [ ] If computational: grid convergence reported
- [ ] If experimental: measurement uncertainties reported
- [ ] 3-5 verdict/position sentences present at section boundaries

### Perspective 4: Domain & Terminology

- [ ] All terminology consistent with: author preferences, PARADIGM.md register, and verified references
- [ ] Chemical mechanisms cited by original publication (GRI-Mech → Smith et al. 1999; AramcoMech → Zhou et al. 2018; etc.)
- [ ] No mechanism name fabricated (verify against original publications in references)
- [ ] Definitions used for key quantities are explicit (which SL definition? which IDT criterion? which Z definition?)
- [ ] Operating conditions are realistic for the studied configuration
- [ ] Modeling assumptions are explicitly stated (flamelet validity: Da >> 1; thin flame: Ka < 1; etc.)
- [ ] "Combustion efficiency" defined if used (CO2 yield? T rise? CO/UHC?)
- [ ] No overclaiming from canonical configurations ("proven for lab jet flame" ≠ "proven for industrial gas turbines")

---

## Phase 5c: Consensus Scoring

Start at **9.0**. Apply deductions based on findings from Phase 5b:

| Severity | Deduction | Examples |
|----------|-----------|---------|
| **Major** | -1.5 per issue | Citation fabrication, missing section, incorrect domain claim, false author names, fabricated performance numbers, missing operating conditions |
| **Moderate** | -0.7 per issue | Citation drift (3+ instances), terminology inconsistency, missing reference, unverified directional claim, overclaiming without caveat |
| **Minor** | -0.2 per issue | Style drift from PARADIGM.md, isolated LLM-tone phrase (1-2 total), formatting inconsistency, missing abbreviation definition |

**Decision thresholds:**
- **≥ 7.0**: Ready for delivery
- **5.0 – 6.9**: Revise identified issues before delivery
- **< 5.0**: Not ready — return to Phase 4 for affected sections

**Consolidation rules:**
- Same root cause creates different paper-level consequences → count separately
- Same root cause with same consequence flagged by 2+ perspectives → count once (hard fix)
- Single-perspective singleton flags → judge on severity, not on count

---

## Phase 5d: Contrarian Synthesis Pass

After completing the standard review, ask one question: **"What would challenge the dominant conclusions of this paper?"**

- [ ] Identify the strongest counter-argument to each main claim
- [ ] If a counter-argument has evidential support, acknowledge in Discussion/Limitations
- [ ] If a counter-argument is hypothetical, note as a caveat
- [ ] Check: does the paper over-claim relative to the evidence?

---

## Style (Calibrated to PARADIGM.md)

- [ ] Heading depth matches template papers
- [ ] Numbering matches template papers (or absent if template forbids)
- [ ] Person (first/third) matches template papers
- [ ] Citation format consistent throughout
- [ ] Terminology consistent with PARADIGM.md register
- [ ] No LLM-tone hedging phrases (Pattern 9 frequency < 3)
- [ ] Paragraph structure: Topic → Evidence → Synthesis (or template's dominant pattern)
- [ ] Equations in Boxes (if template uses Boxes), not inline in body
- [ ] 3-5 verdict/position sentences at section boundaries

---

## Content Quality

- [ ] Word count within target range (from manuscript-info.md)
- [ ] All figures are referenced in text at least once
- [ ] All tables are referenced in text at least once
- [ ] Figure captions: title + brief description (1-3 sentences)
- [ ] Table captions: title + notes where needed
- [ ] All abbreviations defined on first use
- [ ] Consistent use of abbreviations throughout
- [ ] No contractions (can't → cannot)
- [ ] No spelling or grammar errors

---

## Output Format Checks

### If LaTeX:
- [ ] Compiles without errors
- [ ] All citations resolved (no `[?]`)
- [ ] All cross-references resolved (no `??`)
- [ ] All figures visible and correctly placed
- [ ] No overfull/underfull warnings in critical text boxes

### If Markdown:
- [ ] Valid markdown syntax
- [ ] Pandoc conversion tested (if user needs .docx/.pdf)

### If Word (.docx):
- [ ] Document opens correctly
- [ ] Styles applied consistently

---

## Final Verification

- [ ] Read entire manuscript from start to finish (do not skip)
- [ ] Spot-check 5 random citations against Zotero metadata
- [ ] Confirm all user-provided innovation points are addressed
- [ ] Confirm PARADIGM.md style spec is reflected in manuscript
- [ ] Consensus score ≥ 7.0 (if not, revise before delivery)

---

## When an Item Fails

1. Fix before delivery.
2. If the fix is non-trivial (citation issue, structural problem), re-run the relevant perspective checks.
3. Do not ship with any Major issue unresolved. Moderate issues must be acknowledged in quality_report.md if not fixed.
