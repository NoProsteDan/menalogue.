# menalogue. — Quarto starter

1. Install Quarto for macOS, VS Code and GitHub Desktop.
2. Open this folder in VS Code. In Terminal, run `quarto preview`.
3. Review the About and welcome article, add your author information and real publication date. Change any copy before publication.
4. Stop preview with Control+C; run `quarto render` and `touch docs/.nojekyll`.
5. Create or add a Git repository in GitHub Desktop and publish it as a public repository named menalogue. Under Settings > Pages, choose Deploy from a branch, main, /docs, Save.
6. For a registered custom domain, follow GitHub Pages DNS instructions and create a root `CNAME` file containing the domain. Add `site-url` under `website` in `_quarto.yml` after the domain is yours. Render and push again.
7. For new articles copy both files from `_templates` into a new subfolder of `posts`, rename article.qmd to index.qmd, fill in metadata, add real sources, then remove `draft: true` when ready. Render and commit/push each update.

Never put confidential sources or unpublished research in the public Git repository, even when a Quarto page is marked as a draft. Use an external private folder for those files.

This starter contains example editorial copy, no licensed photographs, no analytics and no newsletter. Quarto must be installed locally to generate and test the website.
