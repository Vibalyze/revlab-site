# revlab-site

Legal and support pages for RevLab: https://getrevlab.com

- Pushing to `main` deploys automatically (`.github/workflows/deploy.yml`, GitHub Pages via Actions). The workflow
  fails without deploying if a page is missing or a relative link is broken.
- Domain getrevlab.com is registered at Cloudflare (Vibalyze account, auto-renew). DNS there is DNS-only (grey cloud):
  apex A/AAAA to GitHub Pages, `www` CNAME to vibalyze.github.io. Keep the proxy off or GitHub's certificate breaks.
- The old address https://vibalyze.github.io/revlab-site/ redirects here, so the App Store privacy/support URLs keep working.
