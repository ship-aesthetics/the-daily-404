# The Daily 404 📰

> "All The News That's Fit To 404"

A broadsheet newspaper-style 404 page. Aged paper texture, real news column layout, fake classifieds, halftone photo, and a coupon cutout to get back home — all in a single HTML file with zero images and zero dependencies.

---

## What's Inside

- Blackletter masthead (UnifrakturMaguntia)
- Live date + time auto-filled via JS
- Three editorial columns with genuine funny copy
- CSS halftone "photo" — no actual images
- Sidebar: weather (HTTP codes), classifieds, inside index
- Coupon cutout with scissors ornament to return home
- Aged paper texture via pure CSS (noise + foxing spots)
- Rotate/shadow to look like a real dropped newspaper
- Fully responsive — collapses to single column on mobile

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | None — pure HTML/CSS/JS |
| Fonts | Google Fonts (UnifrakturMaguntia, Playfair Display, PT Serif) |
| Images | Zero |
| Build step | None |
| Deploy | Vercel static |

---

## Run Locally

```bash
git clone https://github.com/YOUR_USERNAME/the-daily-404.git
cd the-daily-404
open index.html
# or
npx serve .
```

---

## Deploy to Vercel

### One-click (drag & drop)
Go to [vercel.com/new](https://vercel.com/new), drag the folder, done.

### Via GitHub
1. Push to GitHub
2. Import repo on Vercel
3. Leave all settings default — Vercel auto-detects static HTML
4. Hit **Deploy**

No build command. No output directory config needed.

---

## How to Use as Your Actual 404 Page

**Next.js** — rename to `404.js` and export as a component, or place `index.html` in `/public/404.html`

**Any static host** — most hosts (Netlify, Vercel, GitHub Pages) serve a file named `404.html` automatically for missing routes.

**Apache/Nginx** — add `ErrorDocument 404 /404.html` to your config.

Just change the `href="/"` on the coupon to point to your homepage.

---

## Customise It

| What | Where |
|---|---|
| Newspaper name | `.masthead-name` text |
| Headline | `<h1 class="main-headline">` |
| Homepage link | `<a href="/" class="coupon">` |
| Columns copy | `.col` paragraphs |
| Classifieds | `.classified` divs |
| Colours | `:root` CSS variables |

---

## Project Structure

```
the-daily-404/
├── index.html   ← the entire page
├── .gitignore
└── README.md
```

---

*Built in under an hour. Zero images. One file. Day 6 of building in public.*