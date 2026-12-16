# CountRights

Public marketing website for **CountRights** — professional bookkeeping,
financial reporting, and accounting data migration services for US small
businesses.

**Live site:** https://countrights.com

## Tech stack

- Pure static HTML/CSS/JS — no build step required
- Bootstrap 4 + jQuery (vendored in `/vendor/`)
- Custom CSS in `/assets/css/`
- Custom JS in `/assets/js/`
- Hosted on GitHub Pages (custom domain via `CNAME`)
- Contact forms submit via [Formsubmit.co](https://formsubmit.co) to `contact@countrights.com`
- IndexNow auto-ping on every push (via `.github/workflows/indexnow.yml`)

## Repository structure

```
/                              # Root: index + service + conversion + legal pages
/resources/                    # 25 SEO/blog articles
/assets/css|js|images|fonts/   # Static assets
/vendor/bootstrap|jquery/      # Vendored libraries
/.github/workflows/            # CI: Pages deploy + IndexNow ping
/CNAME                         # Custom domain (countrights.com)
/robots.txt                    # Allow all + sitemap reference
/sitemap.xml                   # 41 URLs
/dc4d7027532e4e11be04d4e65569a430.txt  # IndexNow verification key
```

## Deployment

The site is deployed via **GitHub Pages**. Every push to `main` goes live
within ~1-2 minutes. The `.github/workflows/pages-build-deployment.yml`
workflow provides an alternative workflow-driven deployment path.

## Forms & anti-spam

All forms POST to `https://formsubmit.co/contact@countrights.com`.
Formsubmit delivers submissions to the inbox without server-side code.

Each form includes these hidden fields:
- `_subject` — email subject line
- `_template` — table-formatted email body
- `_captcha` — set to `false` (we rely on honeypot instead, for better UX)
- `Page Origin` / `Form Type` — tracking fields for identifying the source

**Anti-spam:** A hidden honeypot field (`_honey`) is injected into every
Formsubmit form site-wide via `assets/js/custom.js`. The field is invisible
to human users but bots that auto-fill all fields will populate it, causing
Formsubmit to silently drop the submission. This avoids the UX friction of
a visible CAPTCHA while still blocking most bot spam.

## License

© 2026 CountRights. All rights reserved. No part of this repository may be
reproduced or reused without written permission.
