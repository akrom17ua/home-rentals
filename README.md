# Uzbek Rentals

A static homes & cars rental marketplace prototype (HTML/CSS/vanilla JS, no build step).

## Pages

- `index.html` — landing page
- `listings.html` — browse homes & cars
- `listing-detail.html` / `car-detail.html` — detail pages
- `renter-dashboard.html` / `host-dashboard.html` — dashboards
- `profile.html` — account settings
- `messages.html` — inbox / message a host
- `auth.html` — log in / sign up (demo only, no backend)

## Publish to GitHub Pages

From this folder:

```bash
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**, branch `main`, folder `/ (root)` → Save.

Your site will be live at `https://<your-username>.github.io/<your-repo>/`.

`.nojekyll` is already included so GitHub Pages serves the files as-is without running them through Jekyll.
