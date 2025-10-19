# Tool Hub (i18n-ready, no plugin)
- Two language trees: `/ja/` and `/en/`
- Translate titles/one-liners per tool with `title_en`, `one_liner_en`
- Language switcher & `<link rel="alternate" hreflang="...">` included
- Works on **free GitHub Pages** without extra plugins

## Add a tool
Create `_tools/my-tool.md` with fields:
```yaml
---
title: "日本語タイトル"
title_en: "English Title"        # optional
one_liner: "短い説明（独自要約）"
one_liner_en: "Short English blurb"  # optional
source: "Qiita"
source_url: "https://..."
lang_list: ["Python"]
tags: ["CLI"]
last_updated: 2025-10-19
---
```

## Navigation
- `/ja/` (default), `/en/` mirrors the same collection entries with translated labels.
- If English fields are missing, Japanese values are shown as fallback.
