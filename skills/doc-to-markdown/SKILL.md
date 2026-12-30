---
name: doc-to-markdown
description: Convert PDFs, DOCX, HTML, slides, and rich notes into clean, semantic Markdown preserving structure. Use when migrating docs into repos, wikis, or RAG pipelines.
---

# Doc to Markdown

## Rules
1. Preserve heading hierarchy (`#` → `##` → `###`), lists, tables, footnotes, and code blocks accurately.
2. Strip layout noise (page headers/footers, page numbers, repeated watermarks) without losing substantive text.
3. Keep image captions/alt text and convert links cleanly to `[text](url)`.
4. Flag OCR uncertainty, malformed tables, or missing embedded figures explicitly.
