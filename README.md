# Aziz El Ouaqid | Personal website

[Live website](https://azizelo.github.io/Personal-Website/)

This site uses static HTML, CSS, SVG and a small amount of native JavaScript. It has no package manager, external runtime, build step, tracking script or database.

## Editing

- `index.html`: homepage and writing index.
- `styles.css`: shared responsive editorial design, accessibility and motion.
- `strategy.js`: interactive strategic lenses.
- `blog/letter-to-aui/index.html`: original essay, copyedited in December 2026. Its original public URL is retained.

Add future essays as HTML pages under `blog/<slug>/`, retaining the existing article header and stylesheet. Keep published URLs stable and update the homepage writing index. All paths are relative, so a future custom domain does not require restructuring.

## Hosting

GitHub Pages serves the `gh-pages` branch directly with Jekyll disabled. The `main` branch is the editable source. Update and test the source, then publish the same static tree to `gh-pages`. No dependency installation or build is required. The previous Astro implementation remains in Git history.

For local preview, run `python3 -m http.server 8000` from the repository root.
