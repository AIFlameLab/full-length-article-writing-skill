# LaTeX Writing and Compilation Workflow

When `manuscript-info.md` specifies a `latex_template_dir`, write directly to `.tex` files and auto-compile PDF. This file defines the workflow.

---

## Quick Reference

```
template_dir/           ← user-specified LaTeX template folder
├── template.tex        ← main template file (or similar named)
├── *.cls               ← document class
├── *.sty               ← style files
├── *.bst               ← bibliography style
├── *.bib               ← bibliography database (if pre-existing)
├── figures/            ← figure files
└── ...
```

---

## Phase 0: Template Validation

Before writing, verify the template directory:

1. **Check directory exists:** `ls "<latex_template_dir>"`
2. **Identify key files:**
   - Document class: `*.cls`
   - Template: `*.tex` (find the main template)
   - Bibliography style: `*.bst`
   - Any existing `*.bib` file
3. **Test compilation** with the template as-is:
   ```bash
   cd "<latex_template_dir>"
   pdflatex template.tex   # or xelatex / lualatex
   biber template          # or bibtex template
   pdflatex template.tex
   pdflatex template.tex
   ```
4. If compilation fails, diagnose and inform user before proceeding.

---

## Phase 4: LaTeX Writing Protocol

### File Structure (when using template)

```
project_root/
├── manuscript.tex           # Main manuscript (based on template)
├── manuscript.bib           # Bibliography database (built incrementally)
├── [template_files_copied]  # .cls, .sty, .bst copied from template_dir
├── figures/                 # User's figures
```

### Writing Workflow

1. **Copy template to working area:**
   ```bash
   cp -r "<latex_template_dir>"/* .
   ```
   Keep `.cls`, `.sty`, `.bst` files. Copy figure files if present.

2. **Create manuscript.tex** from the template, replacing placeholder content while preserving:
   - `\documentclass{}` and all preamble
   - `\usepackage{}` declarations
   - `\begin{document}` and `\end{document}`
   - Template-specific commands for sections, figures, tables

3. **Write section by section.** After completing each H2 section:
   ```bash
   pdflatex manuscript.tex
   biber manuscript         # or: bibtex manuscript
   pdflatex manuscript.tex
   pdflatex manuscript.tex
   ```
   Catch compilation errors early — do not accumulate them.

4. **Build the `.bib` file incrementally.**
   - After writing a paragraph with citations, add the corresponding `.bib` entries.
   - Use Zotero's "Export BibTeX" or Crossref's DOI-to-BibTeX for correct formatting.
   - Never re-number citation keys after initial assignment.

### Citation Management in LaTeX

Use the template's citation commands:
```latex
% Method citation
\cite{key} proposed...

% Multi-citation
\cite{key1,key2,key3}

% Textual citation
According to \citet{key}, ...

% Parenthetical
...as demonstrated previously \citep{key1,key2}.
```

**Verification rule**: Before adding a `\cite{key}`, verify:
1. The `key`'s `.bib` entry has complete metadata (author, title, journal, year, DOI)
2. The author list in the `.bib` matches Zotero verbatim
3. The claim in the sentence is supported by the cited paper

### Figure Insertion

Use the template's figure commands. Typical pattern:
```latex
\begin{figure}[t]
    \centering
    \includegraphics[width=0.95\textwidth]{figures/figure_name.pdf}
    \caption{Description of the figure.}
    \label{fig:figure_key}
\end{figure}
```

- Figure files should be in the `figures/` directory.
- Use vector formats (`.pdf`, `.eps`) for plots and diagrams.
- Use `.png` for photographs/screenshots at ≥300 DPI.

### Table Formatting

Match the template's table style. Common combustion journal conventions:
- Three-line table format (top rule, header rule, bottom rule — no vertical rules)
- Consistent decimal precision (e.g., 3 significant figures for emissions data)
- Units in column headers: `Temperature (K)`, `SL (cm/s)`

### Equation Boxes

For display equations (combustion governing equations, reaction mechanisms, turbulence models):
```latex
\begin{Box} % or \begin{framed} or template-specific Box command
\begin{align}
    \frac{\partial \rho}{\partial t} + \nabla \cdot (\rho \mathbf{u}) &= 0 \label{eq:continuity} \\
    \frac{\partial (\rho \mathbf{u})}{\partial t} + \nabla \cdot (\rho \mathbf{u}\mathbf{u}) &=
    -\nabla p + \nabla \cdot \boldsymbol{\tau} + \rho \mathbf{g} \label{eq:momentum}
\end{align}
\caption{Governing equations for reacting flow. $\rho$ = density, $\mathbf{u}$ = velocity,
$p$ = pressure, $\boldsymbol{\tau}$ = viscous stress tensor.}
\end{Box}
```

---

## Compilation Protocol

### Standard Compilation Chain

```bash
# PDFLaTeX + Biber (recommended for most combustion journals)
pdflatex manuscript.tex
biber manuscript
pdflatex manuscript.tex
pdflatex manuscript.tex   # second pass resolves cross-references
```

```bash
# XeLaTeX + BibTeX (if using Unicode/fontspec)
xelatex manuscript.tex
bibtex manuscript
xelatex manuscript.tex
xelatex manuscript.tex
```

```bash
# LuaLaTeX + Biber
lualatex manuscript.tex
biber manuscript
lualatex manuscript.tex
lualatex manuscript.tex
```

### Determine Which Engine to Use

Check the template's `\documentclass` options or look for:
- `fontspec` package → XeLaTeX or LuaLaTeX
- `inputenc` package → PDFLaTeX (likely)
- Check any build script or Makefile in the template dir

### Common Compilation Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `Undefined control sequence` | Missing `\usepackage{}` or misspelled command | Check template preamble for required packages |
| `Citation 'xxx' undefined` | Citation key not in `.bib` or biber/bibtex not run | Add entry to `.bib`; run biber/bibtex |
| `File 'xxx.sty' not found` | Missing style file from template | Copy from template directory |
| `Overfull \hbox` | Line too long | Reword sentence; do not ignore — reviewers notice |
| `Reference 'xxx' undefined` | Missing `\label{}` or need re-run | Add label; re-run pdflatex twice |
| `Font ... not found` | Font not installed | Install font or switch to available font |

### Compilation Quality Checks

After successful compilation, verify:
- [ ] All citations resolved (no `[?]` in PDF)
- [ ] All cross-references resolved (no `??` in PDF)
- [ ] All figures visible and correctly placed
- [ ] No overfull/underfull warnings for text boxes
- [ ] Total page count within target range

---

## Non-LaTeX Output Formats

When `latex_template_dir` is not specified and user chooses an alternative format:

### Markdown (.md)
- Write `manuscript_draft.md` directly.
- Use pandoc for conversion to other formats:
  ```bash
  pandoc manuscript_draft.md -o manuscript.docx
  pandoc manuscript_draft.md -o manuscript.pdf --pdf-engine=xelatex
  ```
- Note: Markdown has limited equation support. For equation-heavy combustion papers, recommend LaTeX.

### Word (.docx)
- Write to Markdown first, then convert:
  ```bash
  pandoc manuscript_draft.md --reference-doc=template.docx -o manuscript.docx
  ```
- If the user provides a Word template (`--reference-doc`), use it.
- For direct `.docx` generation, write Markdown with pandoc-compatible math (`$...$` for inline, `$$...$$` for display).

### Bare LaTeX (.tex, no template)
- Write a minimal `.tex` with standard `article` class.
- Include necessary packages: `amsmath`, `graphicx`, `hyperref`, `natbib` or `biblatex`.
- No template-specific formatting — the user handles styling downstream.

---

## Post-Delivery

After delivering the manuscript:
- Inform the user of the compilation chain used.
- Provide the exact commands needed to recompile.
- List any warnings that remain (overfull boxes, float placement warnings) and note which are cosmetic vs worth fixing.
