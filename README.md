# Failosaurus Rex

Source for [failosaurusrex.com](https://failosaurusrex.com): a weekly newsletter for everyone who was never immediately great at anything. Plain HTML/CSS/JS plus PHP and MySQL, hosted on Hostinger shared hosting. No build step.

## Layout

| Path | What it is |
| --- | --- |
| `index.html`, `home.css`, `home.js` | Homepage |
| `styles.css` | Shared styles, design tokens and self-hosted `@font-face` rules |
| `fonts/` | Bebas Neue and DM Sans (latin woff2), served locally so no third-party requests are made |
| `archive.php`, `archive.css` | Public newsletter archive (`/archive/{slug}`) |
| `library.php`, `library.css`, `library.js` | Guides, tools and attempt logs (`/library/{slug}`) |
| `subscribe.php`, `confirm.php`, `unsubscribe.php` | Double opt-in signup flow |
| `rss.php`, `sitemap.php` | Feed and sitemap (`/sitemap.xml` is rewritten in `.htaccess`) |
| `admin/` | Private operator area: send issues, manage subscribers and library, logs |
| `privacy.html`, `terms.html`, `404.html` | Legal pages and error page |
| `brand/` | Logo system and usage rules, see `brand/README.md` |
| `vendor/` | PHPMailer, committed so Hostinger has the files without running Composer |

## Configuration

Database and SMTP credentials live in `frx-db-config.php`, which is git-ignored and must be created on the server. Never commit it.

## Local preview

PHP pages need a PHP runtime and the MySQL config above. For the static pages:

```bash
python3 -m http.server 8000
```

## Deploying

Push to `main`; the host serves the repository root. After changing CSS or fonts, hard-refresh to bypass caches.

## Design rules

Colors are `#110c08`, `#ede5d8` and `#39ff14` only. Body text stays at WCAG AA contrast, motion respects `prefers-reduced-motion`, and the logo is never straightened. See `brand/README.md`.
