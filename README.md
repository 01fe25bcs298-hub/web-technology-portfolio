# Web Technology Academic Portfolio · 2026

> **LEARN. CODE. CREATE.**

A complete, responsive, multi-page academic portfolio designed for a Computer Science Engineering student to present coursework, practical code implementations, assessments, and web development projects for evaluation — and to embed seamlessly into Google Sites.

---

## Folder Structure

```text
web-technology-portfolio/
├── index.html                    # 1. Home
├── about.html                    # 2. About Me
├── html-css.html                 # 3. HTML & CSS (all concepts + practicals on one page)
├── javascript.html               # 4. JavaScript (concepts + live interactive demos)
├── nodejs.html                   # 5. Node.js (concepts + honest editable lab templates)
├── react.html                    # 6. React.js (concepts + multi-file stacked code blocks)
├── evaluations.html              # 7. Evaluations (blank score tables + Q&A accordions)
├── projects.html                 # 8. Projects (interactive gallery + editable data)
├── contact.html                  # 9. Contact (editable placeholders)
│
├── css/
│   ├── style.css                 # Shared design system, colours & components
│   └── responsive.css            # Tablet & mobile layout rules
│
├── js/
│   ├── main.js                   # Mobile menu, active nav, TOC scroll spy, ?embed=true mode
│   ├── code-copy.js              # One-click copy button for every code block
│   ├── syntax-highlight.js       # Offline zero-dependency syntax highlighter
│   ├── js-demos.js               # Live interactive runners on javascript.html
│   └── projects-data.js          # Editable project list & local Add/Edit/Remove manager
│
├── assets/
│   ├── images/                   # Profile photo placeholder & README
│   └── screenshots/              # Output & project screenshot placeholders & README
│
├── google-sites/
│   ├── README.md                 # Google Sites integration overview
│   ├── embed-guide.md            # Hosting (GitHub Pages / Netlify) + iframe sizing
│   └── page-embed-instructions.md# Embed snippets for all 9 existing Google Sites pages
│
└── README.md                     # This guide
```

---

## How to Open & Run Locally

1. **Open the folder** `web-technology-portfolio` in VS Code or Antigravity.
2. **Run it in your browser:**
   - **Quickest:** Double-click `index.html` to open it directly in Chrome / Edge / Firefox.
   - **Best (optional):** Install the VS Code *Live Server* extension, right-click `index.html`, and click **Open with Live Server**.
   - **Using Python (if installed):** Open a terminal inside `web-technology-portfolio` and run:
     ```bash
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000`.

---

## How to Edit Your Content (Beginner Friendly)

| What You Want to Change | Which File to Edit |
| --- | --- |
| Your name, roll no, semester, college | Search and replace `[Your Full Name]`, `[Your Roll / USN]`, `[Your College Name]` across the HTML files |
| Profile photo | Save your photo into `assets/images/` and update the `<img>` path in `about.html` and `index.html` |
| HTML & CSS concepts or practical code | `html-css.html` |
| JavaScript concepts or practical code | `javascript.html` |
| Node.js performed labs (replace templates) | `nodejs.html` |
| React.js multi-file labs | `react.html` |
| Official marks, grades & viva Q&A | `evaluations.html` |
| Projects & project screenshots | `js/projects-data.js` (permanent) or use **+ Add Project / Edit** on `projects.html` (local preview) |
| Email, LinkedIn, GitHub links | `contact.html` |
| Colours or fonts | Top `:root` section of `css/style.css` |

---

## How to Replace Practical Code & Screenshots

1. **Replace code:** Open the subject HTML file (for example, `html-css.html`), locate the `<pre><code class="language-html">...</code></pre>` block you want to change, and paste your real code. Syntax highlighting and copy-code buttons work automatically.
   - Note for HTML/JSX inside code blocks: escape `<` as `&lt;` and `>` as `&gt;` so the browser prints the tags as text.
2. **Replace screenshots:** Copy your PNG or JPG screenshot into `assets/screenshots/` (no spaces in filename, e.g., `html-practical-01.png`), then update the matching `<img src="assets/screenshots/...">` line right below the code block.

---

## Publishing & Google Sites Integration

See the full step-by-step instructions in:
- [`google-sites/README.md`](./google-sites/README.md)
- [`google-sites/embed-guide.md`](./google-sites/embed-guide.md)
- [`google-sites/page-embed-instructions.md`](./google-sites/page-embed-instructions.md)

Every page supports **`?embed=true`** automatically to hide the duplicate header and footer when embedded inside Google Sites.

---

## Colour Palette

| Element | Hex |
| --- | --- |
| Main background (dark) | `#101D1A` |
| Secondary background | `#20352B` |
| Accent mint | `#B5E5C8` |
| Light background | `#F5F7F4` |
| Sage | `#AFC5B7` |
