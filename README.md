# Meishi Alberta Advanced Diagnostics — Public Marketing Site

A single-page bilingual (English / 简体中文) marketing site for Meishi Alberta Advanced Diagnostics, a joint venture between Passion Venture Capital and the Alberta Centre for Advanced Diagnostics.

## Stack

- Pure static HTML / CSS / JavaScript — no build step, no dependencies
- Fonts loaded from Google Fonts CDN
- Contact form posts to [Formspree](https://formspree.io/) with mailto fallback

## Deployment (GitHub Pages)

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`
4. Choose the branch (typically `main`) and folder `/ (root)`
5. Save. The site will be live at `https://<username>.github.io/<repo-name>/` within a minute or two

### Custom domain

If pointing a custom domain (e.g. `maad-health.com`) at this site:

1. Add your domain in **Settings → Pages → Custom domain**
2. Create a `CNAME` file at the repository root containing only your domain name (e.g. `maad-health.com`)
3. Configure DNS at your registrar:
   - For an apex domain (`example.com`): A records pointing to GitHub's IPs (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)
   - For a subdomain (`www.example.com`): CNAME record pointing to `<username>.github.io`
4. Enable **Enforce HTTPS** once DNS propagates (usually within an hour)

## Contact Form

The contact form submits to `https://formspree.io/f/mqejnjjv`.

To change the endpoint, search for `mqejnjjv` in `index.html` and replace in two places:

1. The `<form action="...">` attribute
2. The `FORM_RELAY_ID` constant in the inline `<script>` block at the bottom

If the network request fails, the form falls back to opening the visitor's email client with `mailto:enquiries@passion-venture.com` pre-filled with the submission contents.

### First-time Formspree setup

Formspree sends a verification email to the configured recipient address the first time someone submits the form. The recipient must click the verification link to activate delivery.

To change the recipient address, log in at [formspree.io](https://formspree.io/) and update the notification email on the form configuration page.

## Content updates

All content lives in `index.html`. Bilingual text uses paired `<span data-en>...</span><span data-zh>...</span>` patterns — when editing copy, update both languages.

The corporate names below should remain in English in both language modes, by client direction:

- Meishi Alberta Advanced Diagnostics
- Passion Venture Capital
- Alberta Centre for Advanced Diagnostics
- P4 Precision Medicine Innovation Centre, Beijing
- International Technology Transfer Network, Beijing
- Hainan Boao Lecheng International Medical Tourism Hospitals
- Haikou International Investment Promotion Bureau

## Design tokens

Defined as CSS custom properties at the top of the `<style>` block in `index.html`:

- `--cream` / `--cream-2` / `--cream-3` — background tiers
- `--ink` / `--ink-2` / `--ink-soft` — text tiers
- `--gold` / `--gold-deep` / `--gold-soft` — accent tiers
- `--serif` (Cormorant Garamond) — headlines, brand
- `--sans` (Inter) — body, UI
- `--noto-zh` — Simplified Chinese fonts (Noto Serif/Sans SC)

## Licence

Copyright © 2026 Meishi Alberta Advanced Diagnostics, Co., Ltd. All rights reserved.
