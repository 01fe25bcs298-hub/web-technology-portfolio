# Google Sites Integration Overview

This folder explains how to publish your coded **Web Technology Academic Portfolio · 2026** and embed it cleanly inside your **9 existing Google Sites pages**.

## Important Fact About Google Sites

Google Sites **cannot** directly import an entire HTML/CSS/JS folder as native, drag-and-drop editable Google Sites pages.

Instead, the professional and maintainable approach is:

1. **Maintain your source code** in Antigravity / VS Code (`index.html`, `css/`, `js/`, `assets/`).
2. **Host the static site for free** using **GitHub Pages**, **Netlify**, or **Vercel** (gives you a stable `https://` URL).
3. **Embed each page** inside your corresponding Google Sites page using **Insert → Embed → Embed code** (with our built-in `?embed=true` mode to hide duplicate menus and footers).

### Difference: Source Code vs Native Google Sites

| Aspect | Coded Website (This Project) | Native Google Sites Blocks |
| --- | --- | --- |
| Where you edit text/code | Antigravity / VS Code | Google Sites editor |
| Syntax highlighting & copy buttons | Built-in | Not available natively |
| Live interactive JS demos | Built-in | Limited / requires embed |
| Updating after edits | Save → push/re-deploy → Google Sites updates automatically! | Manual edits inside Google Sites |

## Guides in This Folder

- [`embed-guide.md`](./embed-guide.md) — Step-by-step hosting (GitHub Pages / Netlify) and iframe sizing settings.
- [`page-embed-instructions.md`](./page-embed-instructions.md) — Ready-to-copy embed code snippets mapped to all 9 of your existing Google Sites pages.
