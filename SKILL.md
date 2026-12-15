---
name: full-length-article-writing
description: >
  Write a full-length academic research article from user-provided manuscript
  information (title, outline, figures, innovation points) with template papers
  accessed via Zotero MCP. The author is the primary driver — detailed chapter-level
  writing instructions and figure discussion strategies in manuscript-info.md take
  highest priority. Supports LaTeX template-based writing with auto-compilation to
  PDF, or multi-format output (.md, .docx, .tex). Use when the user needs a complete
  original research paper — not a review. Trigger on: "write a paper", "generate a
  research article", "写论文", "撰写研究论文", "full paper draft", "manuscript writing".
metadata:
  category: academic-writing
  tags: [research-paper, manuscript, zotero, citation-integrity, latex-compilation, template-calibration]
  version: "2.1.0"
  last_updated: "2026-05-14"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
  - AskUserQuestion
  - WebSearch
  - WebFetch
  - mcp__zotero__zotero_search_items
  - mcp__zotero__zotero_get_item_metadata
  - mcp__zotero__zotero_get_item_fulltext
  - mcp__zotero__zotero_get_annotations
  - mcp__zotero__zotero_get_notes
  - mcp__zotero__zotero_search_notes
  - mcp__zotero__zotero_semantic_search
  - mcp__zotero__zotero_advanced_search
  - mcp__zotero__zotero_search_collections
  - mcp__zotero__zotero_get_collection_items
---

# Full-Length Article Writing Skill

Produce a complete, submission-quality original research paper grounded in the author's manuscript information and template papers from the user's Zotero library. Every citation verified.

This is **not** a fill-in-the-blank template. It is a write-with-verify discipline that calibrates to the user's chosen exemplar papers and outputs directly to the target format.

---

## Important Notice

**This skill is author-centric.** Output quality depends on the completeness of your `manuscript-info.md` and the reliability of your Zotero reference library. Garbage in, garbage out.

**You MUST manually review and revise the AI-generated draft.** The AI produces a first draft, not a camera-ready paper. Verify all claims, citations, numbers, and conclusions against original papers. Iterate by updating `manuscript-info.md` or giving revision instructions. Do not submit AI-generated content without thorough human review.

---

## Quick Start

The user provides all inputs in `./manuscript-info.md`. The skill gathers missing pieces interactively and writes the file before any work begins.

A manuscript project lives in these files (exact files depend on output format):

```
project_root/
├── manuscript-info.md          # User-provided inputs
├── PARADIGM.md                 # Style spec from 2-3 template papers (Phase 1)
├── IMPLEMENTATION_PLAN.md      # Section outline + per-section reference mapping
├── literature_inventory.md     # Verified literature from Zotero
├── manuscript.tex              # LaTeX manuscript (if using LaTeX template)
├── manuscript.pdf              # Compiled PDF (if using LaTeX template)
├── manuscript_draft.md         # Markdown manuscript (if .md output chosen)
├── manuscript.docx             # Word manuscript (if .docx output chosen)
└── quality_report.md           # Pre-delivery quality checklist
```

---

## Core Principles

### 0. Author is the primary driver — follow their writing instructions faithfully

**This is the highest-priority principle.** The author may provide an outline and writing instructions in `manuscript-info.md`, which can extend to:
- A comprehensive paper outline with section-by-section structure
- Detailed writing approach for each section (key arguments, evidence to present, narrative flow)
- Discussion strategy for each figure (what to highlight, how to interpret trends, what conclusions to draw)
- Specific terminology preferences, notation conventions, and citation priorities

When the author provides an outline and instructions, the AI follows them as the primary blueprint. This is not a suggestion — it is the author's direct specification of their paper.

**If the author has NOT provided an outline and writing instructions**, the AI generates them from available information (title, innovation points, figures, references, template papers) and **presents them to the user for approval** before any prose is written. The generated plan must be specific and actionable, not generic.

### 1. Calibrate to template papers
Deep-read 2-3 template papers from Zotero. Extract heading conventions, paragraph rhythm, citation density, terminology register, voice, and visual-element handling. Write spec to `PARADIGM.md`. Re-read before each writing session. See [references/PARADIGM_GUIDE.md](references/PARADIGM_GUIDE.md).

### 2. Every citation must resolve against Zotero
Every `[N]` must pass 4 checks: exists in Zotero, author list matches verbatim, numeric claim in source, directional claim matches source. See [references/CITATION_INTEGRITY.md](references/CITATION_INTEGRITY.md).

### 3. Never fabricate
No invented titles, authors, DOIs, or numbers. No placeholders. If a paper is inaccessible, cite only for contribution-level claims.

### 4. Method descriptions — read first, write after
Retrieve fulltext from Zotero → note actual method names and numbers → write from notes → verify 1-2 numbers against source.

### 5. Match voice to evidence strength
≥2 independent confirmations → state strongly. Single-source/contested → state cautiously. No evidence → say so explicitly.

### 6. Avoid LLM-tone phrases
Strip: "promising results", "may suggest", "interestingly", "it is worth noting that", "garnered significant attention", "paves the way for". **≥3 occurrences = Major quality issue.** See [references/HALLUCINATION_PATTERNS.md](references/HALLUCINATION_PATTERNS.md).

### 7. Equations in Boxes
Display equations (governing equations, reaction mechanisms, key model formulations) in Boxes, not inline. Textbook formulas with no methodological insight can be referenced by name.

### 8. Take positions
Neutral catalogue is LLM default and failure mode. Write 3-5 verdict sentences at section boundaries: "[Approach X] is the most reliable method for [problem Y]." "[Method Z] has yet to demonstrate advantage in realistic conditions."

---

## Intake: manuscript-info.md

The skill reads `./manuscript-info.md` for all inputs.

### Required Fields

| Field | Description |
|-------|-------------|
| **Title** | Paper title (or topic to auto-generate from) |
| **Innovation Points** | 2-5 bullet points defining the paper's novel contributions |
| **Template Papers** | 2-3 Zotero item keys or search queries identifying papers whose style to emulate |
| **Reference Library** | Zotero collection name(s) or search queries defining the literature pool |
| **Target Journal/Venue** | Journal name (e.g., Combustion and Flame, Proceedings of the Combustion Institute, Fuel, Energy & Fuels) |

### Output Format Fields (One Must Be Specified)

| Field | Description |
|-------|-------------|
| **LaTeX Template Dir** | Path to LaTeX template folder (e.g., `./manuscript`) containing `.cls`, `.sty`, template `.tex`, bibliography style files. If set, write directly to `.tex` and auto-compile PDF. |
| **Output Format** | If no LaTeX template: `.md` (Markdown, default), `.docx` (Word via pandoc), `.tex` (bare LaTeX, no template), `.pdf` (via pandoc) |

### Optional Fields

| Field | Description |
|-------|-------------|
| **Outline and Writing Instructions** | Section-by-section outline AND per-chapter writing approach, per-figure discussion strategy, key arguments, figures/tables/experiments details. This is the **highest-priority input** — when provided, it drives all writing decisions. Can range from a simple section list to detailed per-paragraph guidance. If not provided, auto-generated in Phase 3. See `manuscript-info.md` for the fillable template. |
| **Word Count Target** | Desired length (default: 6000-8000 words) |
| **Language** | English / 中文 (default: English) |
| **Domain** | Research domain/sub-domain for context (e.g., combustion kinetics, turbulent combustion, spray combustion, detonation, fire safety, engine combustion, fuel chemistry, emission control, propulsion, power generation) |
| **Terminology Preferences** | Author-specified terminology, abbreviations, and notation conventions |

### Outline and Writing Instructions Format

The author may provide outline and writing instructions at any level of granularity — from a bare section list to detailed per-paragraph guidance. **See `manuscript-info.md` in this directory for the fillable template.**

**Rule**: The more detailed the author's outline and instructions, the more faithfully the AI follows them. The AI's role is to execute the author's vision with scholarly rigor, not to substitute its own judgment for the author's.

### manuscript-info.md Protection

**manuscript-info.md is user-owned.** The skill treats it as read-only for existing content. If auto-generation is needed (title from topic, outline and writing instructions from available information), **propose the changes to the user and wait for consent** before writing. Never lightly modify user-provided values.

### Intake Rules

1. Exists + complete → lock and proceed.
2. Incomplete → ask only for missing fields.
3. Does not exist → create interactively.
4. **Output format**: `latex_template_dir` set → LaTeX + PDF. Not set → ask user.
5. Topic only → generate title, confirm with user.
6. **Outline and writing instructions provided?** → These become the primary writing blueprint (Principle 0). Skip auto-generation for sections the author has specified.
7. **Outline and writing instructions NOT provided?** → Generate comprehensive outline with per-section writing approach in Phase 3, get user approval.
8. Missing template papers → ask user to identify 2-3 exemplars in Zotero.
9. Resolve from user prompt before asking.

---

## Workflow

### Phase 0: Intake Resolution

Read or create `./manuscript-info.md`. Audit against required/optional fields. Elicit only missing fields. Resolve output format. Confirm with user.

**Key check**: Does the author provide an outline and writing instructions? If yes, flag these as the primary blueprint for Phase 3-4. If no, plan for full outline generation in Phase 3.

**Deliverable:** Complete `manuscript-info.md`.

---

### Phase 1: Paradigm Capture from Template Papers

**Goal:** Extract a detailed style specification from 2-3 template papers via deep reading (60-90 min per paper).

Read `references/PARADIGM_GUIDE.md` for the full extraction protocol.

**Actions:**
1. For each template paper → `zotero_search_items` → `zotero_get_item_metadata` → `zotero_get_item_fulltext` → `zotero_get_annotations`.
2. **Deep-read** each template (not skim). Analyze:
   - Structure (section hierarchy, proportions, numbering conventions)
   - Terminology register (domain-specific terms, abbreviations, avoided terms)
   - Citation patterns (format, density, placement)
   - Voice (person, hedging frequency, position-taking)
   - Visual elements (figure/table/equation handling)
   - Paragraph rhythm (dominant pattern per section type)
3. Write consolidated style spec to `PARADIGM.md`. See [references/PARADIGM_GUIDE.md](references/PARADIGM_GUIDE.md) for template.

**Deliverable:** `PARADIGM.md` — the style anchor for all writing.

---

### Phase 2: Literature Collection + Verification

**Goal:** Gather the reference corpus from Zotero, verify every entry at collection time (not later).

Read `references/LITERATURE_WORKFLOW.md`.

**Actions:**
1. Search Zotero using collection names and queries from `manuscript-info.md`.
2. **Verify each paper at entry time** — apply Rules 1, 2, 5 from [references/CITATION_INTEGRITY.md](references/CITATION_INTEGRITY.md):
   - [ ] Title, authors, journal, year, DOI all present (no placeholders)
   - [ ] First and last authors verbatim from Zotero
   - [ ] Abstract accessible
3. Build `literature_inventory.md` organized by manuscript section.
4. Run **gap analysis**: enough baselines? recent literature? contradictory findings included?

**Deliverable:** `literature_inventory.md` — every entry verified.

---

### Phase 3: Outline Finalization

**Goal:** Lock the section structure with per-section reference mapping.

**Two paths depending on whether the author provided an outline and writing instructions:**

#### Path A: Author provided outline and writing instructions

Use the author's outline and per-section writing instructions directly as the blueprint. Validate against template conventions (structure, heading depth) and suggest adjustments if needed, but **do not override the author's intent**. Map each section to supporting references from `literature_inventory.md`. Present the consolidated plan to the user for final confirmation.

#### Path B: Author did NOT provide outline and writing instructions

Generate a comprehensive outline AND per-section writing approach from the available information: title, innovation points, figures, references, and template papers. The generated plan must include:

1. **Complete section structure** with estimated word count per section
2. **Writing approach for each chapter**: what arguments to make, what evidence to present, what narrative flow to follow
3. **Discussion strategy for each figure**: what trends to highlight, how to interpret results
4. **Key verdict sentences** planned at section boundaries
5. **Reference mapping**: which papers support which claims in each section

**Standard structure** (adapt to template conventions and author's domain):

```markdown
## Abstract (150-250 words)
5-element structure: Background → Objective → Approach → Evidence → Key number

## 1. Introduction
### 1.1 Background and Motivation
### 1.2 Literature Review and Problem Positioning
(Integrated literature review — no separate Related Work. Discuss by approach group, not chronologically.)
### 1.3 Contributions and Paper Organization

## 2. Methodology
### 2.1 Overview | 2.2 [Core Contribution 1] | 2.3 [Core Contribution 2] | 2.4 [Implementation]

## 3. Experimental / Computational Setup
### 3.1 [Facility / Framework] | 3.2 Operating Conditions | 3.3 Baselines | 3.4 Metrics

## 4. Results and Discussion
### 4.1 Main Results | 4.2 [Analysis 1] | 4.3 [Analysis 2] | 4.4 Ablation | 4.5 Discussion

## 5. Conclusion
### 5.1 Summary of Contributions | 5.2 Limitations and Future Work

## References
```

**Key structural rules:** No separate Related Work (integrated in §1.2). No flat 10-subsection listing. Max 2 heading levels. Equations in Boxes. 3-5 verdict sentences at section boundaries.

**Actions (both paths):**
1. Map each section to its supporting references from `literature_inventory.md`.
2. Plan tables and figures placement.
3. **Present the complete plan (outline + per-section writing approach) to the user for approval. CHECKPOINT:** Do not write prose until approved.

**Deliverable:** `IMPLEMENTATION_PLAN.md` with approved outline + per-section writing approach + reference mapping.

---

### Phase 4: Manuscript Writing with Per-Claim Verification

**Goal:** Produce the full manuscript, writing section by section with continuous verification.

Read `references/WRITING_STYLE_GUIDE.md` and `references/CITATION_INTEGRITY.md`.

**Priority order during writing:**
1. Author's outline and writing instructions (if provided) — the primary blueprint
2. PARADIGM.md style spec — the stylistic anchor
3. Verified references from Zotero — the factual foundation

#### Writing Micro-Loop (per paragraph)

1. **Re-read** the author's outline and instructions for this section (if provided) and the relevant template paper section from PARADIGM.md.
2. **Re-read** the cited papers' relevant sections via `zotero_get_item_fulltext`.
3. **Write** the paragraph grounded in actual content, using actual terminology and numbers.
4. **Verify** each `[N]` placed: body↔bib match, number match, direction match.
5. **Continue** to next paragraph. Do not advance to next section with unverified citations.

#### Self-Check Cadence

Every 5-6 paragraphs, pause and scan for the 10 hallucination patterns in [references/HALLUCINATION_PATTERNS.md](references/HALLUCINATION_PATTERNS.md). Fix any flags immediately — do not accumulate fixes for later.

#### Writing Discipline

- Follow the author's outline and writing instructions first, PARADIGM.md second. Never revert to a generic academic register.
- Every paragraph has at least one verifiable citation for factual claims.
- Anti-citation-stacking: max 2 clustered citations without discussion per sentence.
- Paragraph structure: Topic → Evidence → Synthesis. 4-8 sentences, one main idea per paragraph.
- Use precise terminology from the author's preferences and the references themselves — never synonymize technical terms.
- Equations in Boxes.
- **Contrarian pass**: After draft, ask "What would challenge the dominant conclusion?" and address in Discussion.

#### LaTeX-Specific (if using template)

Use template's section/citation/figure commands. Build `.bib` incrementally. Compile after each major section. See [references/LATEX_WORKFLOW.md](references/LATEX_WORKFLOW.md).

**Deliverable:** Complete manuscript in the chosen output format (`.tex` + compiled `.pdf`, `.md`, or `.docx`).

---

### Phase 5: Quality Gate

**Goal:** Systematic quality check before delivery. Read `references/QUALITY_CHECKLIST.md`.

#### Phase 5a: Automated Checks (Script-Level)

- [ ] No placeholder DOIs (`grep -nE "xxx|\[TBD\]|\?"`)
- [ ] No numbered headings (if template forbids them)
- [ ] No LLM-tone phrases (3+ occurrences = Major)
- [ ] Citation count within target range
- [ ] LaTeX compiles without errors (if applicable)

#### Phase 5b: Multi-Perspective Self-Review

Run a 4-perspective audit on the complete manuscript:

| Perspective | Focus |
|-------------|-------|
| **Structure & Flow** | Section coherence, narrative arc, transitions, alignment with author's instructions |
| **Citation Integrity** | Body↔bib reconciliation, author verification |
| **Claims & Evidence** | Claim calibration, quantitative accuracy, no overclaim |
| **Domain & Terminology** | Terminology consistency with author preferences and references, assumptions stated, operating conditions specified |

**Synthesis rule**: If ≥2 perspectives flag the same issue independently, treat as hard fix. Single-perspective flags judged on severity.

#### Phase 5c: Consensus Scoring

Start at 9.0. Deduct:
- `-1.5` per Major issue (citation fabrication, missing section, incorrect claim, deviation from author's explicit instructions)
- `-0.7` per Moderate issue (citation drift, terminology inconsistency, missing reference)
- `-0.2` per Minor issue (style drift, formatting, single AI-tone term)

Decision thresholds: ≥7.0 Ready | 5.0-6.9 Revise before delivery | <5.0 Not ready

**Deliverable:** `quality_report.md` + final manuscript.

---

## Safety Boundaries

- Never fabricate paper metadata, numbers, or author lists.
- Never write before intake complete and outline approved.
- **Never deviate from the author's outline and writing instructions without asking.** If a contradiction arises between author instructions and a template convention, flag it and ask.
- Never skip per-claim Zotero verification.
- Never suppress negative results or contradictory evidence.
- **Never modify `manuscript-info.md` without user consent.** If auto-generation is needed (title from topic, outline from title), propose changes first and wait for approval.

## Error Handling

- **Zotero inaccessible**: Inform user, attempt fallback, flag all fallback citations.
- **Template not in Zotero**: Ask user to add it, or use available templates only.
- **<10 references**: Report gap, suggest additions, proceed with verified refs only.
- **LaTeX error**: Read `.log`, fix, recompile. Never ship with errors.
- **Template dir not found**: Ask user to verify path or fall back to bare output format.
- **Citation verification failure**: Stop, resolve, continue. Do not batch failures.
- **Author instructions unclear**: Ask the user to clarify before proceeding. Do not guess.

---

## Reference Map

| File | Phase | When to read |
|------|-------|-------------|
| `references/PARADIGM_GUIDE.md` | Phase 1 | Before extracting style from template papers |
| `references/LITERATURE_WORKFLOW.md` | Phase 2 | Before searching Zotero |
| `references/CITATION_INTEGRITY.md` | Phase 2, 4, 5 | Before adding references; during writing; before delivery |
| `references/WRITING_STYLE_GUIDE.md` | Phase 4 | Before writing each major section |
| `references/HALLUCINATION_PATTERNS.md` | Phase 4 | Self-check every 5-6 paragraphs |
| `references/LATEX_WORKFLOW.md` | Phase 4 | If writing with LaTeX template |
| `references/MCP_SETUP.md` | Phase 0 | If Zotero MCP is not responding |
| `references/QUALITY_CHECKLIST.md` | Phase 5 | Before delivering the manuscript |

---

## Domain Knowledge: Derived from References, Not Hardcoded

This skill does **not** embed a static domain knowledge base. Instead, domain-specific knowledge — terminology, method families, operating condition standards, mechanism names, venue conventions — is derived dynamically from:

1. **The author's manuscript-info.md** (terminology preferences, domain, target venue, innovation points)
2. **The template papers** (terminology register, writing conventions, structural norms)
3. **The verified references** (actual method names, mechanism citations, experimental protocols, terminology as used in the field)

This ensures the manuscript reflects the actual conventions of the author's specific sub-domain, as evidenced by the literature the author has curated, rather than a potentially incomplete or outdated static guide.

---

## Related Skills

- Use `review-article-writing` for writing survey/review papers (not original research).

This skill produces the **content** and **structure** of a full research paper, writing directly to the target format. Formatting is integral, not downstream.
