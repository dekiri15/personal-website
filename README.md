# Personal Website

A simple, dependency-free HTML/CSS/JS portfolio site.

## Files

- `index.html` — page content and structure
- `styles.css` — all styling (light/dark mode via `prefers-color-scheme`)
- `script.js` — small script to auto-update the footer year

## Customize

1. Replace "Your Name" throughout `index.html`.
2. Fill in the About, Projects, and Experience sections with your real content.
3. Update the `mailto:`, GitHub, and LinkedIn links in the Contact section and hero.
4. Optionally add a photo/headshot — put it in `assets/` and reference it in `index.html`.

## Preview locally

Just open `index.html` in a browser, or serve it:

```bash
cd personal-website
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Deploy to GitHub Pages (free hosting)

1. Create a new GitHub repo (e.g. `personal-website` or `yourusername.github.io`).
2. Push this folder to it:

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

3. In the repo on GitHub: Settings → Pages → set Source to the `main` branch, root folder.
4. Your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO/`
   (or `https://YOUR_USERNAME.github.io/` if the repo is named `YOUR_USERNAME.github.io`).

## Connect a custom domain

1. Buy a domain (Namecheap, Cloudflare Registrar, Google Domains, etc.).
2. In the GitHub repo: Settings → Pages → Custom domain → enter your domain. This creates a `CNAME` file in the repo.
3. At your domain registrar, add DNS records pointing to GitHub Pages:
   - For an apex domain (`yourname.com`): add `A` records pointing to
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - For a `www` subdomain: add a `CNAME` record pointing to `YOUR_USERNAME.github.io`
4. Back in GitHub Pages settings, enable "Enforce HTTPS" once DNS propagates (can take up to 24 hours, usually much faster).
