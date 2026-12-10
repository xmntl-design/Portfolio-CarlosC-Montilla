# Portfolio • Carlos C. Montilla — GitHub Pages export

Ready-to-upload copy of the public English portfolio site
(10 case studies: Paneles, Loreto, Comfortdent, Fiesco, Prodin,
MOGAR, Dra. Claudia Gallego, MIB, Escondido, DRANA).

## Contents
- `index.html` — the whole site, 59 KB
- `assets/` — 147 images, 54 MB total

Only external dependency is Google Fonts, which works on GitHub Pages.
All image paths are relative (`assets/...`), so the site works at any
repository name / subpath.

## To publish (repo already exists — do NOT create a new one)
The repository is already created, empty and public:
`https://github.com/xmntl-design/Portfolio-CarlosC-Montilla`

Upload everything in this folder (`index.html` at the root, plus
`assets/`) to the `main` branch. Because the folder is 54 MB with
147 files, the fastest way is git from the command line:

```
git clone https://github.com/xmntl-design/Portfolio-CarlosC-Montilla.git
cd Portfolio-CarlosC-Montilla
cp -r /ruta/a/portfolio-carlos-c-montilla-github-pages/* .
git add .
git commit -m "Publish portfolio"
git push origin main
```

(Uploading through the GitHub web UI also works — every single file
is under the 25 MB web-upload limit — but 147 files by drag-and-drop
is slow.)

Then: Settings → Pages → Build and deployment → Deploy from a
branch → branch `main`, folder `/ (root)` → Save.

The site will be live in about a minute at
`https://xmntl-design.github.io/Portfolio-CarlosC-Montilla/`

No payment, no server, no build step. To update the live site later,
upload the new `index.html` (and any new assets) to the same
repository.

Source: workspace/ts-spaces/portfolio-carlos-c-montilla/ (live v4).
Export prepared 2026-12-10. Nothing was changed in the live site.
