# Verontis Biosystem — Static Site

A self-contained, dependency-free static website recreating the Verontis Biosystem site (previously hosted on Wix), rebuilt with clean HTML/CSS/JS so it can be hosted anywhere for free.

## What's inside

```
verontis-biosystem/
├── index.html          Home
├── about.html           About Us
├── services.html         Services
├── talent-cloud.html      Talent Cloud
├── contact.html          Contact (form is static — see note below)
├── css/style.css         All styling, design tokens at the top
├── js/script.js          Mobile nav toggle + contact form handler
└── assets/               (empty — all graphics are inline SVG, no image files needed)
```

No build step, no dependencies, no frameworks. Fonts (Fraunces + Inter) load from Google Fonts via CDN link tags; everything else is self-contained.

## Deploying to GitHub Pages

1. Create a new repository on GitHub (e.g. `verontis-biosystem`).
2. Push these files to the repository root (or to a `docs/` folder — your choice):
   ```bash
   cd verontis-biosystem
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. In the repo on GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

### Custom domain (optional)
Add a `CNAME` file to the repo root containing just your domain (e.g. `verontis.com`), then point your domain's DNS at GitHub Pages per [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Making the contact form actually send email

Right now `contact.html` just shows a confirmation message locally (see `js/script.js`) — it doesn't send anywhere. To make it functional without a backend, pick one:

- **Formspree** (easiest): sign up free, replace the `<form id="contact-form">` tag's attributes with `action="https://formspree.io/f/yourFormId" method="POST"`, and remove the `preventDefault()` block in `script.js` (or just delete the form-handling JS entirely — Formspree handles the redirect).
- **Netlify Forms**: if you host on Netlify instead of GitHub Pages, just add `data-netlify="true"` to the `<form>` tag — no JS or backend needed.

## Notes on the redesign

- Kept your brand palette (deep teal `#123832`, forest green `#1f6152`, mint accent `#4fd8a0`) and the serif/sans pairing feel of the original — now using **Fraunces** (display serif) + **Inter** (body/UI) from Google Fonts.
- All photography was replaced with lightweight inline SVG line-art (molecule/network motifs) instead of stock photos, so the site has zero image-licensing questions and loads instantly.
- Fully responsive: nav collapses to a mobile menu under 860px, grids stack to single-column on small screens, and all touch targets are sized for mobile.
- Respects `prefers-reduced-motion` and has visible keyboard focus states throughout.
