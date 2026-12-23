# Web Technology Portfolio

> **Learn. Build. Explore.**

A clean, modern, academic Web Technology portfolio focused exclusively on four core web development modules:

1. **HTML & CSS** (`html-css.html`)
2. **JavaScript** (`javascript.html`)
3. **Node.js** (`nodejs.html`)
4. **React.js** (`react.html`)

---

## Active Portfolio Structure

```text
web-technology-portfolio/
├── index.html                     # Landing page (4 module cards)
├── html-css.html                  # Module 01: HTML & CSS (15 concepts + 3 practicals)
├── javascript.html                # Module 02: JavaScript (12 concepts + 4 live demos)
├── nodejs.html                    # Module 03: Node.js (11 concepts + lab templates)
├── react.html                     # Module 04: React.js (12 concepts + multi-file code)
│
├── css/
│   ├── style.css                  # Design system, palette & ?embed=true rules
│   └── responsive.css             # Laptop, tablet & mobile rules
│
├── js/
│   ├── main.js                    # Navigation, active state, TOC spy & ?embed=true
│   ├── code-copy.js               # One-click copy buttons on code blocks
│   ├── syntax-highlight.js        # Offline zero-dependency syntax highlighter
│   └── js-demos.js                # Live interactive runners on javascript.html
│
├── assets/
│   └── screenshots/               # Output screenshot placeholders & README
│
├── google-sites/
│   ├── README.md                  # Google Sites overview
│   ├── embed-guide.md             # Free hosting & iframe setup
│   └── page-embed-instructions.md # Ready-to-copy embed snippets for Home + 4 modules
│
└── README.md                      # This guide
```

*(Earlier secondary HTML pages remain untouched on disk if you ever need to reference them, but they are completely removed from navigation, footers, and the landing page.)*

---

## How to Run Locally

1. Open `web-technology-portfolio/` in VS Code or Antigravity.
2. Double-click `index.html` to view it in your browser, or use the VS Code **Live Server** extension.

---

## Colour Palette

| Element | Hex |
| --- | --- |
| Main dark background | `#101D1A` |
| Secondary dark surface | `#20352B` |
| Accent mint | `#B5E5C8` |
| Light reading background | `#F5F7F4` |
| Sage | `#AFC5B7` |

---

## Google Sites Embedding

Every page works independently and supports **`?embed=true`**, which automatically hides the header navigation, footer, in-page TOC jump bar, breadcrumbs, and module pager so embedded Google Sites pages have zero redundant navigation systems.

See [`google-sites/page-embed-instructions.md`](./google-sites/page-embed-instructions.md) for copy-ready `<iframe>` snippets.
