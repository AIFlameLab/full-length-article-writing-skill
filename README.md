# Full-Length Article Writing Skill

Write a complete, submission-quality original research paper grounded in the author's manuscript information and Zotero reference library. Every citation verified.

## Overview

This skill produces a full academic research article — **not** a fill-in-the-blank template, but a write-with-verify discipline that calibrates to the author's chosen exemplar papers and outputs directly to the target format (LaTeX/PDF, Markdown, or Word).

## Key Features

- **Author-centric**: The author provides outline and writing instructions in `manuscript-info.md` — from a bare section list to detailed per-paragraph guidance. The AI executes the author's vision, not its own.
- **Auto-generation when needed**: If no outline is provided, the AI generates one from the title, innovation points, figures, and references — then requests user approval before writing.
- **Zotero MCP integration**: All literature collected, verified, and cited through the author's Zotero library. No fabricated references.
- **Template calibration**: Deep-reads 2-3 template papers to extract style conventions (structure, terminology, citation patterns, voice) before writing.
- **Per-claim verification**: Every citation checked for existence, author accuracy, numeric accuracy, and directional match against the source.
- **Multi-format output**: LaTeX template with auto-compilation, Markdown, Word (via pandoc), or bare LaTeX.
- **Quality gate**: Multi-perspective self-review with consensus scoring before delivery.

## Important

This skill generates a **first draft** based on your `manuscript-info.md`. Output quality directly depends on:

- The completeness and accuracy of the information you provide
- The reliability of your Zotero reference library

**You MUST manually review and revise the AI-generated draft.** The AI is a writing assistant, not a substitute for your domain expertise. You can iterate by updating `manuscript-info.md` or giving revision instructions. Pay special attention to citations — verify key claims against the original papers. The final manuscript must go through your own manual editing.

---

## Quick Start

### 1. Install the Skill

Copy the skill folder to your Claude Code skills directory:

- **Project-level** (recommended — tracked with your project): copy `full-length-article-writing-skill/` to `./.claude/skills/` (relative to your project root)
- **User-level** (available across all projects): copy `full-length-article-writing-skill/` to `~/.claude/skills/`

```
# Project-level install
cp -r full-length-article-writing-skill/ /path/to/your/project/.claude/skills/

# User-level install
cp -r full-length-article-writing-skill/ ~/.claude/skills/
```

### 2. Prepare Your Manuscript Info

Copy `manuscript-info.md` from the skill folder to your working directory (or anywhere convenient), then fill in your paper details:

```
cp .claude/skills/full-length-article-writing-skill/manuscript-info.md ./manuscript-info.md
```

Edit `manuscript-info.md` and the more complete your input, the better the output.

### 3. Invoke the Skill

In Claude Code, use one of these trigger phrases:

- "write a paper"
- "写论文"
- "撰写研究论文"

The skill reads your `manuscript-info.md`, resolves any missing fields interactively, then proceeds through 5 phases: Intake → Paradigm Capture → Literature Collection → Writing → Quality Gate.

### 4. Review and Revise

**The output is a first draft.** You must manually review and revise it — check citations against original papers, verify domain accuracy, and polish the writing. You can iterate by updating `manuscript-info.md` or giving revision instructions.

## Requirements

- Zotero MCP server configured (see `references/MCP_SETUP.md`)
- Template papers accessible in your Zotero library
- Optional: LaTeX template directory for direct `.tex` output

## File Structure

```
├── SKILL.md                       # Main skill definition
├── references/
│   ├── PARADIGM_GUIDE.md          # Template paper style extraction protocol
│   ├── LITERATURE_WORKFLOW.md     # Zotero literature collection workflow
│   ├── CITATION_INTEGRITY.md      # 5-rule citation verification protocol
│   ├── WRITING_STYLE_GUIDE.md     # Writing standards (voice, paragraphs, abstracts)
│   ├── HALLUCINATION_PATTERNS.md  # 10-pattern self-check during writing
│   ├── LATEX_WORKFLOW.md          # LaTeX compilation and template handling
│   ├── MCP_SETUP.md               # Zotero MCP configuration
│   └── QUALITY_CHECKLIST.md       # Pre-delivery quality gate checklist
```

## Related Skills

- **review-article-writing**: For survey/review papers (literature taxonomy + lineage tracing)
