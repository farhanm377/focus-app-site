
# GitHub Pages Starter for {{APP_NAME}}

A minimal, fast landing site you can deploy to **GitHub Pages** in minutes.
It includes: Home, Privacy Policy, Terms, Support, and a 404 page.

## 1) Create the repo

1. On GitHub, click **New** repository.
2. Name it (e.g.) `{{REPO_NAME}}` and set it to **Public** (recommended for Pages).
3. After creation, upload these files (or push via git).

## 2) Enable GitHub Pages

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, set:
   - **Source**: *Deploy from a branch*
   - **Branch**: `main` (or `master`) and **/ (root)**
3. Save. After 1–2 minutes, the site will be live at:
   - `https://{{GITHUB_USERNAME}}.github.io/{{REPO_NAME}}/` (project site), or
   - `https://{{GITHUB_USERNAME}}.github.io/` (if you instead use a special repo named `{{GITHUB_USERNAME}}.github.io`).

## 3) Replace placeholders

Search-and-replace the following in the HTML files:

- `{{APP_NAME}}`
- `{{APP_TAGLINE}}` (short one-liner)
- `{{DEVELOPER_NAME}}` (your name/company)
- `{{SUPPORT_EMAIL}}` (support contact)
- `{{SITE_URL}}` (the final Pages URL)
- `{{APP_STORE_URL}}` (your App Store link, once live)
- `{{GITHUB_URL}}` (repo URL)
- `{{LINKEDIN_URL}}` (optional)
- `{{DATE}}` (e.g., 13 August 2025)

## 4) Add screenshots

Replace the placeholders in `assets/img/`:
- `icon.png` (1024×1024 recommended, rounded-corner ok)
- `favicon.png` (32×32)
- `og-image.png` (1200×630 for social previews)
- `hero.png` (iPhone mockup/screenshot)

## Optional: Custom domain

- Create a `CNAME` file at the repo root containing your domain (e.g., `app.yourdomain.com`).
- Add DNS `CNAME` from your domain to `{{GITHUB_USERNAME}}.github.io`.

## Optional: Analytics

- If you add any analytics, update `privacy.html` accordingly.

## Apple review tips (Screen Time entitlement)

- Ensure your **Privacy Policy** clearly explains Screen Time data use.
- Provide a **support contact** and **company/developer identity**.
- Add a short **disclosure** on the home page (already included).

---

Made with ♥. Tweak `assets/css/styles.css` for your brand colours (Accent: `--accent`).

