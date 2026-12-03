# Organic Chemistry Revision Handbook (Class XII, Units 6–10)

A static site, no build step. Open `index.html` to start.

## Folder layout

```
index.html                       home page with links to all five units
units/unit06-haloalkanes-haloarenes.html
units/unit07-alcohols-phenols-ethers.html
units/unit08-aldehydes-ketones-acids.html
units/unit09-amines.html
units/unit10-biomolecules.html
.nojekyll                        tells GitHub Pages to serve files as-is
```

## Deploy to GitHub Pages (about 5 minutes)

1. Create a new repository on github.com (for example `chem-revision`). Set it to **Public** (free Pages needs public repos).
2. Upload the contents of this folder to the repository root, so `index.html` sits at the top level. Easiest: on the repo page click **Add file → Upload files**, drag in `index.html`, the `units` folder and `.nojekyll`, then **Commit changes**.
   - Or from a terminal:
     ```bash
     cd github-site
     git init && git add . && git commit -m "Revision handbook units 6-10"
     git branch -M main
     git remote add origin https://github.com/<your-username>/chem-revision.git
     git push -u origin main
     ```
3. In the repo go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, **Branch** to `main`, folder `/ (root)`, then **Save**.
5. After a minute the site is live at `https://<your-username>.github.io/chem-revision/`.

## Updating later

Replace or add files, then commit and push. Pages redeploys automatically.

## Notes

- Every page is self-contained (no external libraries), so it works offline once loaded.
- The search box on each unit page filters the tables live.
