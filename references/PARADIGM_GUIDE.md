# Paradigm Capture Guide

Extract a writing style specification from 2-3 template papers in the user's Zotero library. This spec is the **single source of truth** for style decisions during writing.

---

## Why Paradigm Capture

LLMs default to a generic academic register: hedging-heavy, neutral-catalogue, citation-dense but voice-thin. Real papers in specific fields and venues write differently. Without anchoring to exemplars, the draft drifts toward generic style and becomes hard to retrofit to target-venue standards.

---

## Template Paper Selection

Work with the user to identify 2-3 papers that are:
- From the same target venue (or same tier of venues)
- Published in the last 3 years
- By recognized authors in the field
- Similar in type (original research paper, not review)
- Ideally from the same sub-domain

The papers must be in the user's Zotero library (accessible via `zotero_search_items`).

---

## Extraction Protocol

For each template paper, retrieve via Zotero and analyze:

### 1. Structural Analysis

| Dimension | Questions to answer |
|-----------|-------------------|
| Section hierarchy | H2/H3 only? H4 used? Numbered headings? |
| Section proportions | How many words per section? (e.g., Introduction ~15%, Methods ~30%) |
| Front matter | Abstract length? Keywords section? |
| Back matter | Appendices? Supplementary material reference? |

### 2. Terminology Register

Build a terminology table from the template papers:

| Preferred term | Avoided term | Context |
|---------------|-------------|---------|
| (from paper) | (synonym/different register) | (section where it appears) |

Also note:
- Abbreviation conventions (when is the full form first used?)
- Capitalization patterns (e.g., "Figure 1" vs "Fig. 1" vs "figure 1")
- Domain-specific terms that must be used exactly

### 3. Citation Patterns

| Dimension | Observation |
|-----------|------------|
| Citation format | Numeric `[N]`, author-year `(Author, Year)`, superscript, footnotes |
| Citation density | Average citations per paragraph |
| Citation placement | Start of sentence, end of sentence, mid-sentence |
| Multi-citation | Max citations in one bracket? |
| Self-citation handling | How do authors cite their own prior work? |

### 4. Voice and Rhetoric

| Dimension | Observation |
|-----------|------------|
| Person | First-person ("we", "our") vs third-person ("this work", "the authors") |
| Hedging density | How often do hedging phrases appear per paragraph? |
| Verdict sentences | Do authors take positions, or stay neutral? |
| Contribution framing | How are contributions stated? Bullet list vs integrated paragraph? |

### 5. Visual Elements

| Dimension | Observation |
|-----------|------------|
| Figure referencing | "Figure 1 shows..." vs "As shown in Fig. 1..." |
| Table style | Tri-line (three horizontal rules)? Shaded header rows? |
| Equation handling | Inline (`$...$`), display (`$$...$$`), or Box? |
| Figure caption style | Title-only vs title + description? |

### 6. Paragraph Rhythm

Read 5-8 paragraphs from the Methods and Results sections. Map their internal structure:

Common patterns:
- **Topic → Evidence → Synthesis**: Claim, then citation support, then interpretation
- **Topic → Detail → Detail → Detail**: Claim, then enumerated sub-points
- **Contrastive**: "While X showed Y, our approach Z..."

Record the dominant pattern(s) and which sections use which.

---

## PARADIGM.md Template

```markdown
# Paradigm Style Specification

**Generated from template papers:**
1. [Template Paper 1 Title] ([Zotero Item Key])
2. [Template Paper 2 Title] ([Zotero Item Key])
3. [Template Paper 3 Title] ([Zotero Item Key])

**Date captured:** YYYY-MM-DD

---

## 1. Structure

- Heading depth: [H2 only / H2+H3 / H2+H3+H4]
- Numbering: [none / "1." / "1.1" / "§1"]
- Section proportions: [table mapping section to % of total length]

## 2. Terminology

| Preferred | Avoid | Context |
|-----------|-------|---------|
| | | |

Abbreviation rule: [when is full form first used?]

## 3. Citations

- Format: [numeric [N] / author-year / superscript]
- Density: [N] citations per paragraph (average)
- Placement: [end-of-sentence / mid-sentence / start-of-sentence]

## 4. Voice

- Person: [first-person / third-person / mixed]
- Hedging frequency: [high / medium / low]
- Verdict sentences: [present / absent; if present, where?]

## 5. Visual Elements

- Figure reference style: ["Figure N" / "Fig. N"]
- Table style: [tri-line / shaded / other]
- Equation style: [inline / display / Box]

## 6. Paragraph Pattern

- Dominant pattern: [topic-evidence-synthesis / topic-detail / contrastive]
- Section variation: [any sections that differ from dominant]

## 7. Phrase Inventory

### Transitions used
- Addition: [list actual phrases from papers]
- Contrast: [list]
- Causation: [list]

### Contribution framing
- [How papers state their contributions — exact phrases]

### Methodology introduction
- [How papers transition into methods section]
```

---

## Usage During Writing

- Read `PARADIGM.md` **before** starting each major section.
- When unsure about a stylistic choice, consult `PARADIGM.md` first, then template papers second.
- If the manuscript's style deviates from `PARADIGM.md`, either fix the manuscript or update the spec with justification.
