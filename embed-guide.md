# Publishing & Embedding Guide (Google Sites)

Follow these steps to host your website online and embed it cleanly into Google Sites.

---

## Step 1: Host Your Coded Website Online (Free Options)

### Option A: GitHub Pages (Recommended for Students)
1. Create a free account at [github.com](https://github.com) if you don't have one.
2. Create a new **public** repository named, for example, `web-technology-portfolio`.
3. Upload all files and folders from `web-technology-portfolio/` directly into the repository root (`index.html` must be at the top level).
4. Go to **Settings → Pages**.
5. Under **Build and deployment → Source**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Wait 1–2 minutes. Your live URL will look like:
   ```text
   https://YOUR-USERNAME.github.io/web-technology-portfolio/
   ```

### Option B: Netlify Drop (Fastest Beginner Option)
1. Open [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag and drop your entire `web-technology-portfolio` folder onto the page.
3. Netlify immediately publishes it and gives you a live `https://YOUR-SITE.netlify.app/` URL.

---

## Step 2: Use Built-In `?embed=true` Mode

This portfolio includes automatic Google Sites embed detection in `js/main.js`.

When you add **`?embed=true`** to the end of any page URL:
- The outer dark navigation header is **hidden** (so it doesn't duplicate your Google Sites navigation bar).
- The outer footer and back-to-top button are **hidden**.
- Clicking internal links (like `Explore HTML & CSS` or `Next Page`) automatically keeps `?embed=true` active!

Example:
```text
https://YOUR-USERNAME.github.io/web-technology-portfolio/html-css.html?embed=true
```

---

## Step 3: Embed Into Google Sites

1. Open your Google Site in the editor.
2. Navigate to the matching page (e.g., **HTML & CSS**).
3. In the right sidebar, click **Insert → Embed**.
4. Choose the **Embed code** tab and paste the snippet from `page-embed-instructions.md`.
5. Click **Next → Insert**.
6. Drag the blue corner handles to make the embedded box span the **full width** of the Google Sites content area.
7. Set the **height** generously so content reads cleanly without cramped scrolling:
   - Short pages (Contact, About Me): **1100 px – 1400 px**
   - Home page: **1600 px – 2200 px**
   - Evaluations / Projects: **1500 px – 2000 px**
   - Long subject pages (HTML & CSS, JavaScript, Node.js, React.js): **2400 px – 3200 px** (or leave internal iframe scrolling enabled with `scrolling="yes"` and height ~`950px`–`1200px` for compact display).
8. Click **Publish** in Google Sites to make your changes live.

> **Tip for full-width Google Sites layout:** In Google Sites, choose **Themes → Spacing → Wide** (if available) or stretch the embed block edge-to-edge on the 12-column grid. Because our CSS is fully responsive, it fits cleanly inside Google Sites desktop, tablet, and mobile previews.

---

## Step 4: How to Update After Editing Code

Because Google Sites points to your live hosted URL via an iframe:

1. Edit any HTML, CSS, JS, or screenshot file locally in Antigravity / VS Code.
2. Save your files and preview locally in a browser.
3. Upload/push the updated files to GitHub Pages (or re-drop to Netlify).
4. **You do NOT need to rebuild or re-embed anything in Google Sites!** Just refresh the published Google Site.
