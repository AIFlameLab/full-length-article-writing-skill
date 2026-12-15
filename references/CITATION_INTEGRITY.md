# Citation Integrity Protocol

Every citation in the manuscript must satisfy all 5 rules. This is the most important reference file in the skill.

---

## Rule 1: No Placeholder Citations

Any citation containing `xxx`, `[TBD]`, `?`, stub patterns, or "to-be-filled" notation must be resolved before the manuscript advances.

### Detection
```bash
grep -nE "xxx|\[TBD\]|\?|ref.*TBD|placeholder" manuscript_draft.md
```
Expected: 0 hits at any milestone.

### Resolution
Use Zotero:
```
zotero_get_item_metadata(item_key: "<key>")
```
Or Crossref fallback:
```
WebFetch on https://api.crossref.org/works/<DOI>
```

---

## Rule 2: Author List Verification

Every reference must have its first author (and last author, for fields where the last author is the PI) verified against Zotero metadata. For references with >6 authors, list first 6 + et al. — but the first author must be verbatim.

### LLM Failure Mode

LLMs generate generic-sounding author lists when they don't know the actual authors:
- ✗ "Li Y, Zhang H, Chen X, Wang J." (common Chinese surnames in 4-author pattern — strong fabrication signal)
- ✗ "Smith J, Johnson A, Williams M, Brown D" (English equivalent)
- ✗ "Kim S, Park J, Lee H, Choi M" (Korean equivalent)

### Detection
For each reference, ask:
- Are these 4 of the most common surnames in a major language?
- Do the initials look generic (J, A, M, D)?
- Is this a paper where I might have looked up the title but not the authors?

Any "yes" = suspect. Verify.

### Resolution
```
zotero_get_item_metadata(item_key: "<key>")
  → Extract: creators array with lastName and firstName
  → Use verbatim. Do not re-type or paraphrase.
```

---

## Rule 3: Body ↔ Bibliography Reconciliation

The `[N]` in body text must (a) exist in the bibliography and (b) be the paper the body sentence is actually attributing the claim to.

### LLM Failure Mode — "Citation Drift"

When reorganizing sections or merging paragraphs, citation numbers drift. Body sentence says "Shit et al. introduced clDice [43]" but bibliography [43] is a different paper, and [15] is actually the clDice paper.

### Detection
For each body citation `[N]`:
- Is there a bibliography entry numbered N?
- Does that entry's first author match the author name in the body sentence (if named)?
- Does the claim in the sentence match the cited paper's domain?

### Resolution
Two patterns:

**Pattern A — Single misattribution:** Body says "Author A et al. [N]" but [N] is wrong. Find the correct number and fix.

**Pattern B — Numerical drift:** After section reorganization, all numbers from section 3 onward shifted by some offset. Re-number systematically.

### Prevention
Build the bibliography incrementally during writing. Never batch re-number at the end.

---

## Rule 4: Claim-Direction Verification

For every cited finding (accuracy, F1, p-value, effect size, "higher"/"lower" claim), the body sentence's directional claim must match the source's stated direction.

### LLM Failure Mode

LLMs flip directions when paraphrasing:
- Paper says: "Method A outperforms Method B by 3.2% on benchmark X."
- LLM writes: "Method B achieved results comparable to Method A on benchmark X [N]."

### Detection
For every body sentence with directional language (higher/lower, improved/degraded, better/worse, significant/not significant):
1. Read the cited paper's abstract + results (via `zotero_get_item_fulltext`).
2. Verify the direction matches.
3. If the paper is inaccessible, do not use directional claims — cite only for the contribution-level fact.

### Resolution
Cite directions verbatim from the abstract/results. Don't paraphrase quantitative claims.

---

## Rule 5: Zotero Source Primacy

Every bibliographic entry must trace to a Zotero item. No reference may exist solely from WebSearch or LLM memory.

### Rationale
LLMs can hallucinate entirely plausible-sounding papers (real-sounding title, plausible author list, right venue). The only defense is requiring every reference to resolve against an external authoritative source — in this skill, Zotero.

### Detection
For every bibliography entry:
```
zotero_search_items(query: "<title or first author>", limit: 5)
```
If no Zotero item matches, the reference is unverified.

### Resolution
- Remove unverified references.
- If the user believes the paper exists, ask them to add it to Zotero and re-run verification.
- Never ship a manuscript with unverified references.

---

## Verification Workflow Integration

| Phase | Rules Applied | How |
|-------|--------------|-----|
| Phase 2 (Literature Collection) | Rules 1, 2, 5 | At entry time, before adding to inventory |
| Phase 4 (Writing) | Rules 1, 3, 4 | Per-paragraph as citations are placed |
| Phase 5 (Quality Gate) | All 5 | Systematic final pass |

---

## What to Do When a Rule Failure Is Found

1. **Stop forward writing immediately.** Don't accumulate broken citations.
2. **Resolve** the citation using Zotero metadata.
3. **Fix** both body sentence and bibliography entry.
4. **Check related citations.** A misattribution often signals the same error in 2-3 other places.
5. **Log** the fix in IMPLEMENTATION_PLAN.md change log.
