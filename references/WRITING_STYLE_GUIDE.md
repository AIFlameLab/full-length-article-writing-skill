# Writing Style Guide — Full-Length Research Article

Calibrate all prose to the PARADIGM.md spec. This file defines baseline standards that apply regardless of template-specific calibration, incorporating principles from Gopen & Swan, Zachary Lipton, and flagship review writing practice.

---

## 1. Voice Calibration

### Match Language to Evidence Strength

- ≥2 independent groups confirm → state strongly ("demonstrates", "establishes", "confirms")
- Single-source or contested → state cautiously ("reports", "suggests", "preliminary evidence indicates", "one study found")
- No evidence → say so explicitly ("to our knowledge, no study has examined...", "this remains an open question")

### Avoid LLM-Tone Phrases (AI-Detector Top Features)

Strip these completely:
- "has shown promising results", "may suggest", "may offer significant advantages"
- "interestingly,", "it is worth noting that", "notably,"
- "in recent years, there has been growing interest in"
- "demonstrates the effectiveness of", "plays a crucial role in"
- "has garnered significant attention", "has been widely adopted"
- "paves the way for", "opens new avenues for"
- "revolutionized", "transformative", "breakthrough", "unprecedented"

**Frequency threshold**: 3+ occurrences across the full manuscript = Major quality issue.

### Take Positions (When Evidence Supports)

Neutral catalogue is the LLM default and a failure mode. After presenting evidence, state a position — 3-5 across the manuscript, clustered at section boundaries:

- "Based on the evidence above, [approach X] is currently the most reliable method for [problem Y]."
- "Despite strong benchmark results, [method Z] has not demonstrated performance in realistic conditions."
- "The key bottleneck across all methods remains [specific limitation], not [commonly-assumed constraint]."

---

## 2. Paragraph Structure (Gopen & Swan Principles)

### The 7 Gopen-Swan Principles

1. **Subject-Verb Proximity**: Keep the grammatical subject close to its verb. Readers process subject-verb-object as a unit.
2. **Stress Position**: Put the most important information at the end of the sentence — readers naturally emphasize sentence-final material.
3. **Topic Position**: Put familiar/contextual information at the beginning of the sentence.
4. **Old-Before-New**: Present old (familiar) information before new information within each sentence.
5. **One Unit, One Function**: Each syntactic unit (clause, phrase) should serve a single, clear function.
6. **Action in Verbs**: Express actions as verbs, not as nouns. "We measured..." not "We performed measurements of..."
7. **Context Before News**: Provide context first, then the new finding.

### Paragraph Rhythm

```
Topic Sentence → Supporting Evidence (with citations) → Synthesis / Position
```

- 4-8 sentences per paragraph
- One main idea per paragraph
- Explicit transitions between paragraphs

### Word Choice Rules (Zachary Lipton)

1. **Be specific**: Use "accuracy" or "latency" or "NOx reduction", not "performance"
2. **Drop unnecessary hedging**: Remove "may"/"can" unless genuinely uncertain
3. **Avoid incremental vocabulary**: Don't vary terms for elegance — use the same term for the same concept throughout
4. **Delete intensifiers**: "very", "quite", "extremely" add no information
5. **Precision over brevity** (Jacob Steinhardt): State assumptions formally, define before use, provide intuition AND rigor

### Micro-Level Tips (Ethan Perez)

- Minimize pronouns (use the noun if there is any ambiguity)
- Put verbs early in the sentence
- Unfold apostrophes (cannot, do not, it is — not can't, don't, it's)
- Delete filler words ("actually", "basically", "essentially")
- Avoid vague "this" — "this result" or "this approach", not just "this"
- Prefer active voice in Introduction, Methods, and Discussion

---

## 3. 5-Element Abstract Formula

Every abstract must contain these 5 elements:

| Element | Signal Phrases | Quality Criterion |
|---------|---------------|-------------------|
| **1. Background/Context** | "remains unclear", "a key challenge in", "despite advances" | States why the problem matters |
| **2. Objective/Approach** | "this study aims to", "we propose", "this work introduces" | States WHAT the paper does |
| **3. Methods** | "using", "applied to", "validated on" | States HOW it was done |
| **4. Results** | "results show", "achieved", "demonstrates", specific numbers | MUST contain at least one quantitative finding |
| **5. Conclusion/Significance** | "our findings suggest", "contributes to", "enables" | States WHY the results matter |

**Critical**: A "data-free results" abstract (no quantitative finding) = Major finding in quality check. The Results element must contain at least one specific number.

---

## 4. Section-Specific Guidance

### Introduction

**Literature Review and Problem Positioning (§1.2):**
- Group prior work by approach/methodology, NOT chronologically
- For each group: summarize the approach → state limitations → transition to gap
- Use comparative language between works ("While [N1] addressed... [N2] focused on...")
- Every cited work must EARN its citation: contribution summary, comparison with another work, OR specific limitation
- **Anti-pattern**: "Several methods have been proposed [1,2,3,4,5]." → Replace with: "Methods fall into two categories: [approach A] methods [1-3], which [summary], and [approach B] methods [4,5], which [summary]."
- Max 2 clustered citations without discussion per sentence

**Contributions (§1.3):**
- State explicitly: "This paper makes the following contributions:"
- Each contribution maps to an innovation point from manuscript-info.md
- End with paper roadmap

### Methodology

- Start with an overview figure/paragraph describing the full approach
- For each component: motivation → design → implementation details
- Use actual names from implementation, not generic placeholders
- Include enough detail for reproducibility
- Define all notation before use
- State all assumptions explicitly

### Experimental / Computational Setup

- **Domain-specific operating conditions** (derive from template papers and references):
  - P, T0, φ, fuel composition, Re or u'/SL, burner/combustor geometry
  - For kinetic simulations: mechanism name + original citation, reactor model
  - For CFD: grid resolution, GCI, turbulence model, combustion model, boundary conditions
  - For experiments: diagnostic technique, measurement uncertainty
- Datasets: name, source, size, splits
- Baselines: justify each choice, state implementation source (official/custom)
- Metrics: define each, cite standard references

### Results and Discussion

- Start with main results (table or figure)
- Discuss trends, not just numbers: "Method X improves Y by Z% on [condition], with the largest gains on [specific subset]"
- Ablation: isolate the effect of each component
- Negative results: report honestly
- Discussion: return to the motivation from Introduction, interpret in context of prior work
- Limitations: acknowledge explicitly
- Future work: concrete suggestions, not "more research is needed"

### Conclusion

- Mirror contributions from Introduction
- State main takeaway in 1-2 sentences
- No new information, no new citations

---

## 5. Citation Formatting

### In-Text
```markdown
# Method citation
"Author et al. [N] proposed..."

# Data citation
"...achieved 0.89 F1 on Dataset X [N]"

# Multi-citation (max 3-4; beyond that, regroup)
"Multiple approaches have addressed this [N1, N2, N3]"

# Comparative
"While [N1] focused on architecture, [N2] addressed data efficiency"
```

### Anti-Citation-Stacking Rules
1. Max 2 clustered citations without discussion per sentence
2. Every cited work must earn its place with: contribution summary, comparison, or limitation
3. Narrative over parenthetical: integral citations for key works
4. Funnel-appropriate density: background (up to 2 clustered), problem statement (each individually discussed)

---

## 6. Equation Handling (Box Rule)

Display equations (governing equations, reaction mechanisms, turbulence models) go in **Boxes**, not inline. Textbook formulas with no methodological insight (ideal gas law) can be referenced by name.

See LATEX_WORKFLOW.md for LaTeX implementation. For equation examples, refer to the template papers in PARADIGM.md.

---

## 7. Terminology Consistency

- Define all abbreviations on first use
- Use the same term for the same concept throughout — don't alternate synonyms
- Terminology must follow: (1) author preferences from manuscript-info.md, (2) PARADIGM.md register, (3) dominant usage in verified references. Do not interchange terms with specific technical definitions for vague synonyms.
- If PARADIGM.md specifies a term, use it exactly
- If the user specifies terminology preferences in manuscript-info.md, those take highest priority

---

## 8. Figure and Table Conventions

```
# Figure reference (match PARADIGM.md convention)
"As shown in Figure 1..." or "As shown in Fig. 1..."

# Table reference
"Table 1 summarizes..." or "Experimental results (Table 2) show..."

# Cross-reference
"...as described in Section 3.1..."
```

- Every figure and table must be referenced before it appears
- Figure captions: title + brief description (1-3 sentences)
- Table captions: title (details in table notes)

---

## 9. Language-Specific Notes

### English
- Consistent dialect (American or British — match target venue)
- No contractions in formal academic prose
- Latin abbreviations: e.g., i.e., et al. (check venue style for italicization)

### Chinese (中文)
- 使用规范学术中文
- 术语首次出现标注英文原文："大涡模拟 (large eddy simulation, LES)"
- 避免口语化表达
- 适当使用hedging："表明"而非"证明"，"可能"而非"必然"
- 参考文献格式遵循 GB/T 7714（如目标期刊无特殊要求）
