# Aadi Patel — Engineering Portfolio

Static site for GitHub Pages. No build step: the HTML files are the site.

## Publish on GitHub Pages
1. Create a public repository named `<your-github-username>.github.io`.
2. Upload everything in this folder to the repository root (drag and drop on GitHub works).
3. Settings → Pages → Source: "Deploy from a branch" → `main` / `(root)` → Save.
4. After a minute or two the site is live at `https://<your-github-username>.github.io`.

## Swapping in real images
Placeholders live in `assets/img/` as `.svg` files. Add your photo with the same base name
(e.g. `xrp-hero.jpg`) and change the matching `src="...svg"` to `.jpg` in the page, or send the
images to Claude and it will do the swap.

## Files
- `index.html` — homepage (About, skills, project cards)
- `projects/*.html` — four case studies (IDEC / IMRD)
- `resume.html` + `assets/Resume_AadiPatel.pdf` — resume
- `assets/css/style.css` — shared styling
