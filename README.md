
# Technedelia — Maths in 5 (VaRiSoBuSh) — jonesville.co.uk

Static landing page ready for GitHub Pages.

## How to deploy
1. Create a new GitHub repo (public). Suggested name: `jonesville-co-uk` or any name.
2. Upload all files from this folder to the repo root.
3. In **Settings → Pages**, set **Source: Deploy from branch**, branch `main`, folder `/ (root)`.
4. In **Custom domain**, enter: **jonesville.co.uk** and save.
5. In your domain DNS, set:
   - A records for root: 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153
   - CNAME for www → yourusername.github.io
6. Wait 10–30 minutes for DNS to propagate.

## Edit content
- Update `index.html` sections.
- Optional: tweak styles in `assets/css/style.css`.
