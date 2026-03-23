# SnapEvent marketing site

Static landing page for GitHub Pages deployment.

## Files

- `index.html` — landing page
- `privacy.html` — privacy policy page
- `styles.css` — shared site styles
- `assets/` — screenshots, demo GIF, poster image, font
- `CNAME` — custom domain for GitHub Pages

## Local preview

```bash
cd marketing-site
python3 -m http.server 8080
```

Open <http://localhost:8080>

## GitHub Pages setup

### 1. Create a repo
Recommended repo name:

- `snapevent-site`

Then push the contents of `marketing-site/` to that repo.

### 2. Add custom domain
This repo already includes:

```text
snapevent.familee.au
```

inside the `CNAME` file.

### 3. Enable Pages
In GitHub:

- go to **Settings → Pages**
- source: **Deploy from a branch**
- branch: **main**
- folder: **/ (root)**

### 4. DNS records
At the DNS provider for `familee.au`, add:

- **Type:** CNAME
- **Name / Host:** `snapevent`
- **Value / Target:** `<your-github-username>.github.io`

Example:

- `snapevent` → `yourname.github.io`

### 5. Wait for SSL
GitHub Pages will provision HTTPS after DNS resolves.

## Suggested next improvements

- replace contact email if needed
- add real Play Store / test link when available
- replace placeholder privacy wording with final production policy
- add favicon/app icon
- add analytics only when useful
