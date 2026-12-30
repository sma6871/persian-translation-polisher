# Negaresh Validation & Copyedit Layer (لایهٔ اعتبارسنجی و ویرایش نگارش)

This file summarizes how **[negaresh](https://github.com/Aricept094/negaresh)** by [@Aricept094](https://github.com/Aricept094) (MIT License) fits into the `persian-translation-polisher` pipeline as an optional, complementary reference and deterministic validation layer.

> **Attribution & Scope:** All rules, CLI tools, skills, and MCP server code belong to the upstream [negaresh](https://github.com/Aricept094/negaresh) project. This guide links to upstream rather than duplicating its rulebook.

---

## 1. Role in the Pipeline

`negaresh` runs **after Stage 4 (Orthography, BiDi & i18n)** and **before finalizing Stage 5 output**:

- **Complementary, not a replacement:** It does **not** replace Salsi (loanword policy), Lahne-Man (de-machining and voice), or `persian-writing` / BiDi engineering rules.
- **Validation, copyedit, and naturalization:** Use it to catch mechanical or orthographic slips missed during drafting and to double-check standard Iranian Persian grammar, usage, and flow.
- **Graceful fallback:** If the `negaresh` skill, CLI, or MCP server is **not** installed in the environment, apply the same judgment criteria manually from documentation alone.
- **Safety constraints:** Never alter code blocks, inline code, URLs, markdown links, identifiers, or variable placeholders, and never invent facts or content.

---

## 2. Typical Triggers

Invoke this optional validation step when:

- Completing any full polish pass (right before delivering the final output in Stage 5).
- The user asks for standard Persian copyediting, smoothing, or checking, e.g.:
  - `ویرایش کن` (copyedit)
  - `روانش کن` (naturalize / smooth out)
  - `چک کن` (check / deterministic audit)

---

## 3. High-Level Deterministic Checks

When `negaresh` is available via CLI, skill, or MCP, its deterministic checks cover (at a high level):

- **Letter normalization:** Arabic vs. Persian letters (`ي` / `ك` → `ی` / `ک`).
- **Spacing & ZWNJ:** Half-space (`\u200C` / نیم‌فاصله) placement and spacing around affixes/compounds.
- **Digits & punctuation:** Standard Persian digits in prose and proper Persian punctuation spacing/marks.
- **Machine-Persian patterns:** Common translationese / machine-Persian sentence shapes.
- **Listed calques:** Known literal translation calques and awkward borrowed structures.

Consult the upstream repository for the authoritative rule set and full check list.

---

## 4. Upstream Install & Reference Pointers

- **Repository (MIT):** https://github.com/Aricept094/negaresh
- **PyPI package:** https://pypi.org/project/negaresh/

### Claude Code (Skill + MCP Plugin)
```bash
/plugin marketplace add Aricept094/negaresh
/plugin install negaresh@negaresh
```

### MCP Server (`uvx` / `pip`)
Add to your MCP client config (Claude Desktop, VS Code, Codex CLI, Gemini CLI, etc.):
```json
{
  "mcpServers": {
    "negaresh": {
      "command": "uvx",
      "args": ["negaresh", "serve"]
    }
  }
}
```
Or install locally via `pip install negaresh` and run `negaresh serve`.

### Other Clients
- **VS Code:** `code --add-mcp '{"name":"negaresh","command":"uvx","args":["negaresh","serve"]}'`
- **Codex CLI:** `codex mcp add negaresh -- uvx negaresh serve`
- **Gemini CLI:** `gemini extensions install https://github.com/Aricept094/negaresh`
