# Page-by-Page Google Sites Embed Instructions

Replace **`https://YOUR-SITE-URL`** below with your actual GitHub Pages or Netlify URL (no trailing slash).

Example:
- GitHub Pages: `https://yourname.github.io/web-technology-portfolio`
- Netlify: `https://your-portfolio.netlify.app`

---

## Mapping of Your 9 Existing Google Sites Pages

| # | Google Sites Page Name | HTML File | Recommended Iframe Height |
| - | --- | --- | --- |
| 1 | Home | `index.html?embed=true` | `1800px` |
| 2 | About Me | `about.html?embed=true` | `1400px` |
| 3 | HTML & CSS | `html-css.html?embed=true` | `1200px` (scrollable) or `4200px` |
| 4 | JavaScript | `javascript.html?embed=true` | `1200px` (scrollable) or `4200px` |
| 5 | Node.js | `nodejs.html?embed=true` | `1200px` (scrollable) or `3200px` |
| 6 | React.js | `react.html?embed=true` | `1200px` (scrollable) or `3200px` |
| 7 | Evaluations | `evaluations.html?embed=true` | `1600px` |
| 8 | Projects | `projects.html?embed=true` | `1400px` |
| 9 | Contact | `contact.html?embed=true` | `1100px` |

---

## Ready-to-Use Embed Snippets

Paste each snippet into **Insert → Embed → Embed code** on its matching Google Sites page.

### 1. Home
```html
<iframe src="https://YOUR-SITE-URL/index.html?embed=true" title="Home — Web Technology Portfolio 2026" style="width:100%;height:1800px;border:0;display:block;border-radius:12px;overflow:hidden;" loading="lazy"></iframe>
```

### 2. About Me
```html
<iframe src="https://YOUR-SITE-URL/about.html?embed=true" title="About Me — Web Technology Portfolio 2026" style="width:100%;height:1400px;border:0;display:block;border-radius:12px;overflow:hidden;" loading="lazy"></iframe>
```

### 3. HTML & CSS
```html
<iframe src="https://YOUR-SITE-URL/html-css.html?embed=true" title="HTML & CSS — Web Technology Portfolio 2026" style="width:100%;height:1200px;border:0;display:block;border-radius:12px;" scrolling="yes" loading="lazy"></iframe>
```

### 4. JavaScript
```html
<iframe src="https://YOUR-SITE-URL/javascript.html?embed=true" title="JavaScript — Web Technology Portfolio 2026" style="width:100%;height:1200px;border:0;display:block;border-radius:12px;" scrolling="yes" loading="lazy"></iframe>
```

### 5. Node.js
```html
<iframe src="https://YOUR-SITE-URL/nodejs.html?embed=true" title="Node.js — Web Technology Portfolio 2026" style="width:100%;height:1200px;border:0;display:block;border-radius:12px;" scrolling="yes" loading="lazy"></iframe>
```

### 6. React.js
```html
<iframe src="https://YOUR-SITE-URL/react.html?embed=true" title="React.js — Web Technology Portfolio 2026" style="width:100%;height:1200px;border:0;display:block;border-radius:12px;" scrolling="yes" loading="lazy"></iframe>
```

### 7. Evaluations
```html
<iframe src="https://YOUR-SITE-URL/evaluations.html?embed=true" title="Evaluations — Web Technology Portfolio 2026" style="width:100%;height:1600px;border:0;display:block;border-radius:12px;" scrolling="yes" loading="lazy"></iframe>
```

### 8. Projects
```html
<iframe src="https://YOUR-SITE-URL/projects.html?embed=true" title="Projects — Web Technology Portfolio 2026" style="width:100%;height:1400px;border:0;display:block;border-radius:12px;" scrolling="yes" loading="lazy"></iframe>
```

### 9. Contact
```html
<iframe src="https://YOUR-SITE-URL/contact.html?embed=true" title="Contact — Web Technology Portfolio 2026" style="width:100%;height:1100px;border:0;display:block;border-radius:12px;" loading="lazy"></iframe>
```

---

## Optional Alternative: Full-Portfolio Single Embed

If you prefer not to embed each page separately, you can embed **`index.html`** (without `?embed=true`) so the coded site's own 9-page navbar stays visible inside your Google Sites Home page.
However, embedding each page individually with **`?embed=true`** keeps your existing Google Sites menu cleanly in sync with each page.
