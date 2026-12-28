# Pages deployment

Only generated static files belong in `site/`. They are public as soon as they are pushed.
Run **Deploy verified portfolio** manually on main using the reviewed public commit SHA
and `DEPLOY-SITE`. The workflow checks the file list, links and noindex before uploading
the contents of `site/` as the Pages root. Keep Pages configured for GitHub Actions
and restrict the github-pages environment to main.
