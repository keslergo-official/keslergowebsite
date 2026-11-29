# Kesler Go website

The live site at https://www.keslergo.com, built by GitHub Pages (Jekyll).

**To post a Field Note, see [POSTING-GUIDE.md](POSTING-GUIDE.md).**

## How it's organised

```
index.html, services.html, about.html, field-notes.html,
bazi-calculator.html, contact.html    Main pages
_posts/                               Field Notes, one file per entry
_layouts/note.html                    Design of a Field Note entry
_includes/                            Shared pieces of the entry page
assets/img/                           Photos, logos, icons (new blog photos: assets/img/notes/)
assets/js/                            Bazi calculator and contact form
.pages.yml                            Settings for the Pages CMS editor
_config.yml                           Jekyll settings
CNAME                                 www.keslergo.com
sitemap.xml, robots.txt               For search engines (the sitemap updates itself)
```

`index.html` and `field-notes.html` list the entries automatically. Their Field Notes sections are generated, so new entries don't need editing there.

## Publishing

Settings → Pages → Deploy from a branch → **main**, **/(root)**.
Custom domain: www.keslergo.com, with Enforce HTTPS ticked.

## DNS (GoDaddy)

- 4 × A record, name `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 (no other A records for `@`)
- CNAME `www` → keslergo-official.github.io
- Leave the Microsoft 365 email records (MX, autodiscover, TXT) unchanged.

## Contact form

The form posts to Formspree. Replace `YOUR_FORM_ID` in `contact.html` (the form's action address) with the ID from your Formspree form (formspree.io → New form).
