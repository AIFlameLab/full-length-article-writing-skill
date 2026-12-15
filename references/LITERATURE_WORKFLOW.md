# Literature Workflow

Protocol for collecting and verifying literature from the user's Zotero library.

---

## Source Priority

Zotero is the **primary and authoritative** source for all references. Every paper cited in the manuscript must be retrievable from Zotero.

### Source Hierarchy

| Priority | Source | When to use |
|----------|--------|-------------|
| 1 (Primary) | Zotero | All references — the canonical source |
| 2 (Fallback) | WebSearch + WebFetch | Only when Zotero is inaccessible or a paper is missing |
| 3 (Last resort) | Ask user to add to Zotero | For papers not in library that are essential |

**Rule:** If a paper is only accessible via fallback sources, flag it in the quality report and mark it for user verification.

---

## Collection Protocol

### Step 1: Identify Zotero Collections

From `manuscript-info.md`, get the Zotero collection name(s) or search queries.

```
zotero_search_collections(query: "<collection name>")
```

If the user specifies a collection by name, use it directly. If they specify search terms, use `zotero_search_items`.

### Step 2: Retrieve Collection Items

```
zotero_get_collection_items(collection_key: "<key>", detail: "full", limit: 200)
```

For large collections, paginate or use search to filter.

### Step 3: Keyword Search

Supplement collection retrieval with targeted keyword searches:

```
zotero_search_items(query: "<keyword 1> <keyword 2>", limit: 50)
zotero_advanced_search(conditions: [
  {field: "title", condition: "contains", value: "<term>"},
  {field: "year", condition: ">=", value: "2022"}
])
zotero_semantic_search(query: "<natural language description of research problem>")
```

### Step 4: Retrieve Full Content

For each paper selected for the manuscript:

```
zotero_get_item_metadata(item_key: "<key>")
zotero_get_item_fulltext(item_key: "<key>")
zotero_get_annotations(item_key: "<key>")   # User highlights = signals of importance
zotero_get_notes(item_key: "<key>")         # User notes = additional context
```

---

## Verification at Entry (CRITICAL)

**Do not batch verification.** Verify each paper as it is added to the literature inventory.

For each paper:

- [ ] **Metadata complete**: Title, all authors, journal/venue, year, volume, issue, pages, DOI (at minimum: title, first author, year, DOI or PMID or arXiv ID)
- [ ] **No placeholders**: No `xxx`, `[TBD]`, `?`, or stub strings anywhere
- [ ] **Authors match**: First and last author names from Zotero metadata — do not re-type or paraphrase
- [ ] **Abstract accessible**: Either `abstractNote` field or fulltext is retrievable
- [ ] **Venue verified**: Journal/conference name matches what Zotero reports

If any check fails:
1. Try to resolve from Zotero metadata.
2. If Zotero metadata is incomplete, try Crossref (`WebFetch` on `api.crossref.org/works/<DOI>`).
3. If still incomplete, flag the paper as "partially verified" in the literature inventory — it can be cited for contribution-level claims only, not for specific numbers.

---

## Literature Inventory Structure

Build `literature_inventory.md` with this structure:

```markdown
# Literature Inventory

**Generated:** YYYY-MM-DD
**Zotero collections searched:** [list]
**Total papers screened:** N
**Total papers selected:** N

---

## Papers by Manuscript Section

### Introduction / Background
| # | Title | First Author | Year | Zotero Key | Status |
|---|-------|-------------|------|------------|--------|
| 1 | | | | | verified |

### Related Work
| # | Title | First Author | Year | Zotero Key | Status |
|---|-------|-------------|------|------------|--------|

### Baselines / Comparative Methods
| # | Title | First Author | Year | Zotero Key | Status |
|---|-------|-------------|------|------------|--------|

### Methodology Support
| # | Title | First Author | Year | Zotero Key | Status |
|---|-------|-------------|------|------------|--------|

---

## Full Bibliography Entries

[1] Full verified entry...
[2] Full verified entry...
...

---

## Papers Considered but Not Used
| Title | Reason excluded |
|-------|----------------|
| | |

---

## Access Gaps
| Paper | Missing | Resolution |
|-------|---------|------------|
| | | |
```

---

## Gap Analysis

After initial collection, run:

1. **Breadth check**: Are all sub-areas in the outline covered?
2. **Recency check**: Are ≥50% of references from the last 3 years?
3. **Diversity check**: Are multiple research groups represented (not all from one lab)?
4. **Contradiction check**: Are there papers with conflicting findings? (They must be included, not suppressed.)
5. **Negative results check**: Are there papers showing negative or null results? (Include them, don't cherry-pick positives.)

For each gap found, run additional Zotero searches to fill it.

---

## Fallback When Zotero Is Inaccessible

If Zotero MCP is not responding:

1. Tell the user: "Zotero MCP is not accessible. I can proceed with WebSearch/WebFetch for open-access sources, but closed-access papers will be inaccessible. Would you like to (a) fix the Zotero connection, (b) proceed with open-access only, or (c) provide PDF paths directly?"
2. If proceeding without Zotero: use WebSearch + WebFetch on arXiv, PubMed, and open-access venues.
3. Flag every fallback citation explicitly in the literature inventory: `[FALLBACK]` tag.
4. In the quality report, list all fallback citations and recommend the user verify them against the actual papers.

---

## When References Are Too Few

If the user's Zotero library has fewer than 10 relevant papers:

1. Tell the user the count and ask if they can add more papers to Zotero.
2. Suggest specific search terms for them to find and add papers.
3. Proceed only with what's available — do not fabricate references to reach a target count.
4. Note the thin reference base in the quality report.
