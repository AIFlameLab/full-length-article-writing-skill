# MCP Server Configuration

Set up Zotero MCP for use in literature collection and verification.

---

## Zotero MCP (Primary)

### Step 1: Install the MCP Server

```bash
pip install zotero-mcp
```

Repository: https://github.com/54yyyu/zotero-mcp

### Step 2: Obtain Zotero API Credentials

1. Open https://www.zotero.org/settings/keys in your browser (log in if needed)
2. Click **"Create New Private Key"** — a key will be generated; copy it as your **API Key**
3. Your **User ID** is displayed on the same page
4. Save both values — you'll need them in Step 3

> The API Key and User ID are both on https://www.zotero.org/settings/keys. No need to visit other pages.

### Step 3: Configure Claude Code

Add to `~/.claude/mcp.json` (user-level, available across all projects) or `.mcp.json` (project-level):

```json
{
  "mcpServers": {
    "zotero": {
      "command": "python",
      "args": ["-m", "zotero_mcp"],
      "env": {
        "ZOTERO_API_KEY": "<your-api-key>",
        "ZOTERO_USER_ID": "<your-user-id>",
        "ZOTERO_API_URL": "https://api.zotero.org"
      }
    }
  }
}
```

Or for local Zotero (with Zotero running):

```json
{
  "mcpServers": {
    "zotero": {
      "command": "python",
      "args": ["-m", "zotero_mcp"]
    }
  }
}
```

### Available Tools

| Tool | Purpose |
|------|---------|
| `mcp__zotero__zotero_search_collections` | Find collections by name/keyword |
| `mcp__zotero__zotero_get_collection_items` | List all items in a collection |
| `mcp__zotero__zotero_search_items` | Search items by keyword |
| `mcp__zotero__zotero_get_item_metadata` | Get full metadata for an item |
| `mcp__zotero__zotero_get_item_fulltext` | Get full paper text from attached PDF |
| `mcp__zotero__zotero_get_annotations` | Get user highlights/notes on a paper |
| `mcp__zotero__zotero_get_notes` | Get user notes for an item |
| `mcp__zotero__zotero_search_notes` | Search across user notes |
| `mcp__zotero__zotero_semantic_search` | Semantic search across library |
| `mcp__zotero__zotero_advanced_search` | Advanced multi-condition search |

---

## Verification Helpers (Fallback)

When Zotero metadata is incomplete:

### Crossref (DOI Verification)
```
WebFetch on https://api.crossref.org/works/<DOI>
  → Returns JSON: title, author, container-title, volume, issue, page, DOI, published-print
```

### arXiv (Preprint Verification)
```
WebFetch on https://arxiv.org/abs/<arxiv_id>
  → Returns: title, authors, abstract
```

### PubMed (Biomedical)
```
WebFetch on https://pubmed.ncbi.nlm.nih.gov/<PMID>/
  → Returns: title, authors, journal, year, DOI, abstract
```

---

## When Zotero MCP Is Not Responding

1. Check that Zotero desktop app is running (for local mode).
2. Check that the API key is valid (for web API mode).
3. Try the direct Zotero API as a fallback:
```bash
curl -s "http://localhost:23119/api/users/<USER_ID>/collections"
```
4. If all fail, inform the user and ask whether to proceed with WebSearch/WebFetch fallbacks. Flag all fallback citations in the literature inventory and quality report.
