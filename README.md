# brand.supercitizen.org

The SuperCitizen brand site — guidelines and downloadable assets. Served at
**https://brand.supercitizen.org**.

This is a **static site**: a single self-contained `index.html` (the brand
guidelines — the silcrow mark, the six pigments, the three typefaces, and the
voice principles) plus the brand asset files. No build step, no framework.

## Structure

```
index.html                     The brand guidelines (self-contained; web fonts via Google Fonts)
favicon.svg · favicon.ico · apple-touch-icon.png   Site icons (the silcrow)
svg/                           Vector marks + wordmark lockups (text-as-paths, font-independent)
png/                           Raster exports of the same
favicons/                      Full favicon set (16–512, apple-touch, android-chrome)
social/                        Open Graph image (+ SVG source)
supercitizen-brand-bundle.zip  The complete kit in one download
```

## Develop

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4173    # then open http://localhost:4173
```

## Deploy

Any static host. On Vercel, deploy this directory with **no framework preset** —
it serves `index.html` at `/` and the asset folders as-is. Point the
`brand.supercitizen.org` domain at the deployment.

## Notes

- The mark is the silcrow (§), set in Newsreader Regular and scaled horizontally
  by 1.18 (the "Open" cut). Wordmark lockups have their text converted to vector
  paths, so the SVGs render identically without the Newsreader font installed.
- These marks identify SuperCitizen specifically. Within the project, use them
  freely.
- The main site (`supercitizen.org`) links here from its footer and from a
  right-click on the header logo.
