# CARI Project Page

Static project page for CARI and the CAVR benchmark.

## Current Features

- Interactive `3 x 5`, `3 x 6`, and general `3 x K` chain diagrams.
- Explicit reference chains, visible query prefix, recursive rollout states,
  and final-answer state.
- Five complete local CAVR sample exports with `3 x 5` matrices, eight answer
  candidates, and recorded target choices.
- Responsive desktop and mobile layouts.

## Local Preview

```bash
python3 -m http.server 8732 --directory "/Users/hwan/Documents/New project/cari_project_page"
```

Open `http://localhost:8732`.

## Publish With GitHub Pages

Create a repository named `cari-project-page`, then run:

```bash
cd "/Users/hwan/Documents/New project/cari_project_page"
git init
git branch -M main
git add .
git commit -m "Publish CARI project page"
git remote add origin https://github.com/OWNER/cari-project-page.git
git push -u origin main
```

In the repository, open **Settings > Pages**. Under **Build and deployment**,
choose **Deploy from a branch**, select `main` and `/(root)`, then save.

The project-site URL is:

```text
https://OWNER.github.io/cari-project-page/
```

The URL remains unchanged when page content is updated. Commit and push later
changes to `main`; GitHub Pages redeploys the same site.

