# Kesler Go — website

A plain HTML site (no build step, no frameworks). It runs on GitHub Pages as-is.

```
index.html            Home
services.html         Services
about.html            About
field-notes.html      Field Notes
bazi-calculator.html  Bazi Calculator (runs in the visitor's browser)
contact.html          Contact (form is sent through Formspree)
assets/img/           Logo, icons and photos
assets/js/bazi.js     Four Pillars calculator
assets/js/contact.js  Contact form sending + thank-you message
CNAME                 The test address: kesler.chellevergara.com
.nojekyll             Tells GitHub Pages to serve the files exactly as they are
```

## 1. Connect the contact form (Formspree, free)

GitHub Pages only serves files; it can't receive form submissions. Formspree receives them and emails each inquiry to you.

1. Go to https://formspree.io and sign up with the email address that should receive inquiries.
2. Click **+ New Form**, name it "Kesler Go website", and create it.
3. Copy the form's ID: the short code at the end of its endpoint, e.g. `https://formspree.io/f/xbjnqwer` → `xbjnqwer`.
4. Open `contact.html`, search for `YOUR_FORM_ID`, and replace it with your ID. Save.
5. After the site is live, send a test inquiry. Formspree asks you to confirm your email on the first submission; after that, inquiries arrive in your inbox.

Free plan: 50 submissions a month. Until step 4 is done, the form tells visitors to email kesler@keslergo.com instead.

## 2. Put the site on GitHub

1. Sign in at https://github.com and click **New repository**.
2. Name it e.g. `keslergo-site`, set it to **Public** (free GitHub Pages needs public repos), and create it.
3. On the new repo page, click **uploading an existing file**.
4. Open this folder on your computer, select **everything inside it** (not the folder itself) and drag it into the browser. Click **Commit changes**.
   - On a Mac, `.nojekyll` is hidden in Finder. Press **Cmd + Shift + .** to show hidden files, or skip it: the site still works without it.
5. Go to **Settings → Pages**. Under "Build and deployment", set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, and click **Save**.
6. After about a minute, the page shows "Your site is live at https://YOUR-USERNAME.github.io/keslergo-site/". Open it and check that it works.

## 3. Test it on kesler.chellevergara.com

1. Sign in wherever chellevergara.com's DNS is managed (your domain registrar, or Cloudflare if you use it).
2. Add a DNS record:
   - **Type:** CNAME
   - **Name / Host:** `kesler`
   - **Value / Target:** `YOUR-USERNAME.github.io` (your GitHub username, lowercase, with no repo name)
   - On Cloudflare, set the proxy to **DNS only** (grey cloud).
3. In the repo, go to **Settings → Pages → Custom domain**, enter `kesler.chellevergara.com`, and click **Save**. (The `CNAME` file already contains this.)
4. Wait for the DNS check to pass (minutes, sometimes up to a few hours), then tick **Enforce HTTPS**.
5. Visit https://kesler.chellevergara.com.

**Prefer a different test address?** Edit the `CNAME` file and use that name in steps 2–3.
**Prefer chellevergara.com/keslergo-site instead of a subdomain?** This only works if chellevergara.com itself is already served by GitHub Pages from your account. If it is, delete the `CNAME` file and skip this section: the repo appears at `chellevergara.com/keslergo-site/` automatically.

## 4. Making changes later

On GitHub, open any file, click the pencil icon, edit, and **Commit changes**. The site updates within a minute or two.

## 5. When you launch on the real domain

1. In every `.html` file, delete the line `<meta name="robots" content="noindex, nofollow">`. It is there so Google doesn't index the test site.
2. Every page also carries the test address `https://kesler.chellevergara.com/` in its canonical link, social-card tags and structured data, as do `sitemap.xml` and `robots.txt`. Find-and-replace that address with the final one (for example `https://keslergo.com/`) across all files.
3. Change `CNAME` to the final domain (e.g. `keslergo.com`) and update **Settings → Pages → Custom domain** to match.
4. At that domain's DNS, add four **A** records for `@` pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`, plus a **CNAME** for `www` pointing to `YOUR-USERNAME.github.io`.
5. In Formspree, under the form's settings, you can restrict submissions to your domain.
6. Add the domain in Google Search Console and submit `sitemap.xml` so the Field Notes entries are found quickly.

## Notes

- **Field Notes entries:** each entry is its own page (`2027-year-of-the-fire-goat.html`, `2027-forecast-year-of-the-rat.html`, `2027-forecast-year-of-the-ox.html`), with its own title, description, canonical link, social-card tags and Article + breadcrumb structured data. The Field Notes page lists them with their excerpts.

- **Bazi calculator:** pure JavaScript, nothing sent anywhere. Checked against reference dates (1 Jan 2000 = 戊午 day; 10 Feb 2024 = 甲辰 day, 丙寅 month, 甲辰 year).
- **Fonts:** Futura and Soleil are paid fonts. Visitors who don't have them see Jost and Figtree (free Google Fonts). To use the real fonts, license web versions (e.g. through Adobe Fonts) and add their embed code to each page's `<head>`.
- **Placeholders still on the site:** client testimonials (Home) and the Healing House photo (About).
