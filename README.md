# Adhith Sivaharen — Portfolio

This is a dependency-free, responsive static portfolio. Open index.html directly in a modern browser or serve this folder locally with `python3 -m http.server 8000` and open http://localhost:8000.

## Personalise before public launch
- Edit `profile` at the top of script.js to update the professional email, LinkedIn, GitHub, or the résumé PDF path. A public-safe résumé is included; do not replace it with a copy containing private referee details.
- Put your PDF and photographs in the assets folder. Replace each photo-placeholder in index.html with an img element using the correct relative filename, meaningful alt text, and optional caption. Add the CSS rule `.photo-grid img{width:100%;height:240px;object-fit:cover;border-radius:10px}`.
- Check the photography Instagram handle and all employment dates before publishing.
- Update the case study text in script.js with verified methods and findings. The current diagrams are conceptual; they contain no fabricated metrics.
- Remove the photography section if you prefer a purely professional portfolio.
- Never add private immigration, personal finance or confidential work details.

## Publish free on GitHub Pages
1. Log in to GitHub and create a new **public** repository named `YOUR-USERNAME.github.io`, replacing YOUR-USERNAME with your actual GitHub username in lowercase.
2. Upload index.html, styles.css, script.js, README.md, and the assets folder (if populated) to the root of the repository. Commit the files.
3. Go to repository **Settings → Pages**. Under Build and deployment, choose Deploy from a branch, select the main branch and /(root), then Save.
4. Wait for GitHub Pages to finish publishing. Your user site address will be https://YOUR-USERNAME.github.io/.
5. Revisit the Pages settings or Actions tab if deployment fails. Future commits update your site.

GitHub Pages on GitHub Free requires a public repository. Everything published there is public: review the source and assets first. No custom domain, paid hosting, or build service is required.

Official docs:
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Files
- index.html — content, structure and metadata
- styles.css — responsive layout, accessible colour themes and print-independent styling
- script.js — theme persistence, mobile navigation, project filters and case studies, contact configuration
- assets/ — add your own photos and résumé here
