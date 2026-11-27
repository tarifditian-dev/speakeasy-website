# Speakeasy — www.thespeakeasy.co.in

Website for Speakeasy Japanese language classes. Plain HTML, no build step, hosted free on GitHub Pages.

## Files
| File | What it does |
|---|---|
| `index.html` | The whole website (design, content, scripts) |
| `CNAME` | Tells GitHub Pages to serve the site on `www.thespeakeasy.co.in` |
| `robots.txt`, `sitemap.xml` | Help Google find and index the site |

## 1. Edit before launch
Open `index.html` and change:
- **Phone / WhatsApp** — at the bottom, in the `EDIT THESE SETTINGS` block: `WHATSAPP_NUMBER` and `PHONE_DISPLAY`.
- **Promo countdown** — `BATCH_DEADLINE` (date the "enrol now" ad counts down to; it hides itself after that date).
- **Top ribbon ad** — the `<div class="ribbon">` near the top of `<body>`.
- **Email** — `info@thespeakeasy.co.in` (search and replace if different).

## 2. Put it on GitHub
1. Go to https://github.com/new → name the repo `speakeasy-website` → **Public** → Create.
2. Click **uploading an existing file**, drag in `index.html`, `CNAME`, `robots.txt`, `sitemap.xml`, `README.md` → **Commit changes**.

   *(Or with Git: `git remote add origin https://github.com/<you>/speakeasy-website.git && git push -u origin main`)*
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
4. Same page → **Custom domain**: `www.thespeakeasy.co.in` → Save.

## 3. Point the domain (at your domain registrar — GoDaddy, Hostinger, BigRock, etc.)
Open DNS settings for `thespeakeasy.co.in` and add:

| Type | Name / Host | Value |
|---|---|---|
| CNAME | `www` | `<your-github-username>.github.io` |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

Delete any old A/CNAME records for `@` and `www` that point elsewhere (e.g. "parked" pages).
DNS takes from a few minutes up to 24–48 hours. When GitHub shows the domain as verified, tick **Enforce HTTPS** in Settings → Pages.

## 4. Ads
- **Promo ads (your own)** — the top ribbon and the dark "New N5 batch" banner are your advertising spots; edit their text anytime.
- **Google AdSense (earn from ads)** — apply at https://adsense.google.com with `thespeakeasy.co.in`. After approval:
  - paste Google's `<script ...adsbygoogle.js...>` tag in `<head>` (there's a marked comment),
  - replace each `<div class="ad-slot">Advertisement</div>` with Google's `<ins class="adsbygoogle">` code,
  - add an `ads.txt` file in this repo with the line Google gives you.
- **Google / Meta ads pointing to this site** — use `https://www.thespeakeasy.co.in/#contact` as the landing URL; the form sends enquiries straight to WhatsApp.

## 5. After launch
- Add the site in Google Search Console and submit `https://www.thespeakeasy.co.in/sitemap.xml`.
- Any edit you commit on GitHub goes live within a minute or two.
