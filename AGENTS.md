# Denner Santana — QA portfolio

Bilingual (EN/PT) single-page portfolio, live at https://dennermaestro.github.io/Portfolio.io/.

## How it is built

`index.html` is generated. Do not edit it by hand: change the files in `source/`, rebuild from the repo root and commit the result in the same change.

```bash
python3 source/build.py source .   # Python 3, no dependencies
python3 -m http.server 8000        # preview at http://localhost:8000
```

- `source/content.json`: copy in EN and PT
- `source/build.py`: page structure, metadata and project links
- `source/ill.py`: illustrations
- `source/styles.css`, `main.js`, `fx.js`, `motion.js`: styles and behaviour, inlined on build
- `source/logos/`: company logos, matched by file name (`cardif`, `bayer`, `accenture`)

`api-portfolio/` is the previous site, kept online. It is not generated, so edit it directly. The new site links to it: keep its path.

## Content rules

- Every text change goes in both languages, in `en` and `pt`.
- Job titles, dates, metrics and tools are facts from Denner's resume. Do not invent, round or add any; ask when one is missing.
- Do not add availability notes ("open to remote", time zones). They were removed on purpose.

## Code rules

- Vanilla HTML, CSS and JS with no dependencies. The page stays self-contained, apart from Google Fonts.
- Colours are the CSS custom properties at the top of `source/styles.css`. A new one needs light and dark values.
- Animations respect `prefers-reduced-motion`.

## Before opening a pull request

- Rebuild, and check that `index.html` matches the sources.
- Check the page in EN and PT, light and dark, desktop and phone: no horizontal scroll, no console errors.
- Merging to `main` publishes the site.
