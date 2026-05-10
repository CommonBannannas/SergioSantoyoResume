# Sergio Santoyo — CV Site

A single-page CV site built with plain HTML + CSS. No build step. Deploys to GitHub Pages in about three minutes.

## Files

```
cv-site/
├── index.html                                 ← main page
├── style.css                                  ← all styles
├── assets/
│   └── Sergio_Santoyo_Resume.pdf              ← downloadable PDF
└── README.md
```

## Deploy to GitHub Pages

You have two options. Option A gives you a clean URL at the root of your username (`sergiosantoyo.github.io`). Option B is fine if you'd rather keep this as one repo among many.

### Option A — User site (recommended)

This gives you the cleanest URL.

1. Create a new public repo on GitHub named **exactly** `<your-username>.github.io`. For example, if your username is `sergiosantoyo`, the repo must be `sergiosantoyo.github.io`.
2. Copy every file from this `cv-site/` folder into the **root** of that repo.
3. Commit and push to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial CV site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
4. In the repo on GitHub, go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main / (root)**, and save.
5. Wait one to two minutes. Your site goes live at `https://<your-username>.github.io`.

### Option B — Project site

Use this if you want the site to live in a normal repo, e.g. named `cv` or `resume`.

1. Create a new public repo (any name, say `cv`).
2. Copy every file from `cv-site/` into the root of that repo and push as above.
3. **Settings → Pages → Deploy from a branch → main / (root)**.
4. Site goes live at `https://<your-username>.github.io/cv/`.

If you use a project site, the PDF download link continues to work as-is because it's a relative path.

## Custom domain (optional)

If you own a domain (say `sergiosantoyo.dev`):

1. In your DNS provider, add either an `ALIAS`/`ANAME` for the apex to `<your-username>.github.io`, or a `CNAME` from `www` to the same target.
2. In the repo, create a file named `CNAME` (no extension) at the root containing only your domain, e.g.:
   ```
   sergiosantoyo.dev
   ```
3. In **Settings → Pages → Custom domain**, enter the same domain and tick **Enforce HTTPS** once the certificate provisions.

## Updating your CV

When you update the PDF (recompile `resume.tex` to `resume.pdf`):

```bash
cp path/to/new/resume.pdf assets/Sergio_Santoyo_Resume.pdf
git add assets/Sergio_Santoyo_Resume.pdf
git commit -m "Update CV"
git push
```

When you update the site's text content, edit `index.html`, push, done. The site rebuilds automatically.

## Local preview

To preview before pushing:

```bash
# from inside the cv-site/ folder
python3 -m http.server 8000
# then open http://localhost:8000 in a browser
```

Or just double-click `index.html` — the relative paths and Google Fonts work fine over `file://`.

## Tech notes

- No JavaScript dependencies beyond a small inline snippet to set the year in the footer.
- Inline SVG icons — no icon library, no external assets except the PDF and Google Fonts.
- Mobile-responsive at any width down to ~320px.
- A `@media print` block in the stylesheet makes the page itself print decently if anyone opts to print rather than download the PDF.
- The Open Graph meta tags give you a reasonable preview if anyone shares the URL on social/messaging apps.
