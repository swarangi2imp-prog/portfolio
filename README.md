# Portfolio — Swarangi Patil

Static portfolio website (HTML, CSS, JavaScript). No build step.

## Run locally (VS Code)
1. Open this `portfolio` folder in VS Code (File → Open Folder).
2. Install the **Live Server** extension.
3. Right-click `index.html` → **Open with Live Server**.

Opening `index.html` by double-click also works, but Live Server is recommended.

## Publish on GitHub Pages
1. Create a repository and upload everything in this folder (`index.html` at the top level).
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Live at `https://<username>.github.io/<repo>/`.

## Structure
- `index.html` — homepage
- `projects/` — social media, character design, posters, children's book
- `css/style.css`, `js/main.js` — styles and interactions (timings are labelled in `main.js`)
- `assets/` — images

GSAP, Lenis, StPageFlip and the fonts load from CDNs, so an internet connection is required.
