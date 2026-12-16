# R. X. Wang — Curriculum Vitae & Portfolio

Standalone static website and downloadable A4 PDF for **R. X. Wang**, styled in a plain white-paper, black-ink typewritten CV layout and deployed to Cloudflare Pages.

- **Live Portfolio & CV:** https://rxwang-portfolio.pages.dev/
- **Downloadable PDF:** https://rxwang-portfolio.pages.dev/R_X_Wang_CV_Portfolio.pdf

## Repository Contents

- `index.html` — Single-file typewritten CV & portfolio web app with category filtering and `@media print` A4 rules
- `_headers` — Cloudflare Pages security, cache, and `Content-Disposition` PDF headers
- `R_X_Wang_CV_Portfolio.pdf` — Pre-rendered downloadable PDF generated from `index.html`

## Regenerate PDF

```bash
/usr/bin/google-chrome --headless=new --disable-gpu --no-sandbox \
  --no-pdf-header-footer \
  --print-to-pdf=/home/virgilxw/rxwang-portfolio/R_X_Wang_CV_Portfolio.pdf \
  file:///home/virgilxw/rxwang-portfolio/index.html
```

## Deploy to Cloudflare Pages

```bash
export PATH="/home/virgilxw/.local/node/bin:$PATH"
set -a && source ~/.cloudflare_env && set +a
npx -y wrangler@3 pages deploy /home/virgilxw/rxwang-portfolio \
  --project-name=rxwang-portfolio --branch=main --commit-dirty=false
```
