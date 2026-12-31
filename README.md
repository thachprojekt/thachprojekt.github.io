# Thach + Architecture — Portfolio starter

A lightweight static portfolio for GitHub Pages, with one shared JSON data source for the website and selected-project PDF export.

## 1. Edit your profile
Open `data/profile.json` and change the brand, name, title, email, location, intro and portrait path.

## 2. Add or edit projects
Open `data/projects.json`. Each project has an `id`, title, category, year, location, role, cover image, description, facts, sections and gallery.
- Use a unique, URL-friendly `id` for every project.
- Set `featured` to `true` to show it on the home page.
- Set `includeInPdf` to `true` to preselect it in the PDF export page.
- The PDF page still lets you select or deselect projects for each export.

## 3. Add images
Upload image files into `assets/images/` and update their paths in `projects.json`.
Use JPG or WebP. For public portfolio images, aim for 1600–2400 px on the long edge and optimize file sizes. Do not upload confidential drawings or client material without permission.
The included SVG images are placeholders. Replace them with your own approved project images.

## 4. Preview locally
Because the site loads JSON with `fetch()`, do not open `index.html` directly as a file. Run a local web server from this folder:
- Python: `python -m http.server 8000`
- Then visit `http://localhost:8000`

## 5. Publish with GitHub Pages
1. Create a public repository named exactly `YOUR-USERNAME.github.io`.
2. Upload all files and folders from this package to the repository root (not the zip file itself).
3. In repository Settings → Pages, choose `Deploy from a branch`, branch `main`, folder `/ (root)`, then Save.
4. Wait for the deployment and open `https://YOUR-USERNAME.github.io`.

## 6. Export a selected-project PDF
1. Open `https://YOUR-USERNAME.github.io/export.html`.
2. Select the projects to include.
3. Choose `Preview / Save PDF`.
4. In the print dialog choose Save as PDF, A4, Landscape. Enable background graphics if you want the full print styling.
5. Check the PDF before sending it. Browser print dialogs vary slightly.

## Notes
- This is a static site: no paid hosting, database or backend required.
- The site and PDF read the same `data/profile.json` and `data/projects.json`.
- GitHub Pages serves public repository content. Only publish images and project information you have permission to share.
- Keep a backup of the repository on your computer.
