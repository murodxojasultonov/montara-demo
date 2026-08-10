# MONTARA — concept demo site

A one-page premium website concept for **MONTARA**, a mountain honey brand, built as a work sample for a freelance web design & development application.

**Live demo:** https://murodxojasultonov.github.io/montara-demo/

> This is an independent concept demo. The brand content, prices and lab figures are illustrative placeholders and the site is not affiliated with, or endorsed by, any existing company.

---

## What it demonstrates

| Requirement from the brief | How it's covered here |
|---|---|
| Modern, premium visual style | Editorial serif/sans pairing, honey-amber palette on warm cream, generous whitespace, CSS-only gradient artwork (no stock photos needed for the demo) |
| Mobile-responsive layout | Fluid type via `clamp()`, CSS grid, breakpoints at 1000 / 860 / 520 px, off-canvas mobile menu |
| Brand story, origin, quality | Dedicated `Story`, `Origin` and `Quality standards` sections with real honey-industry metrics (moisture, HMF, diastase, pollen analysis) |
| Product pages / formats | 4 product cards — 250 g, 500 g, 1 kg, gift set — with pricing and order CTAs |
| Instagram / Telegram / WhatsApp / contact | Messenger button row, click-to-call, order form, floating Telegram FAB |
| Uzbek + English versions | Full UZ / RU / EN switcher — instant, no reload, remembers choice, reflected in the URL (`?lang=en`) and `<html lang>` |
| Basic SEO | Per-language `<title>` and meta description, Open Graph + Twitter cards, `hreflang` alternates, canonical, `robots.txt`, `sitemap.xml`, JSON-LD `Organization` + `Product` |
| Easy for the owner to update | All copy lives in one dictionary (`script.js` → `I18N`); on a real build this maps to a CMS (Webflow CMS / WordPress ACF) |
| Performance | No framework, no build step, no images to download — one HTML, one CSS, one JS file; fonts preconnected and `display=swap` |
| Accessibility | Skip link, focus-visible outlines, ARIA on menu/lang controls, semantic landmarks, `prefers-reduced-motion` support |

## Stack

Plain HTML, CSS and vanilla JavaScript — deliberately dependency-free so the demo loads instantly and can be hosted anywhere. A production build of this brief would ship on **Webflow** (CMS + native localization) or **WordPress + ACF + Polylang**, depending on whether e-commerce is needed.

## Run locally

```bash
git clone https://github.com/murodxojasultonov/montara-demo.git
cd montara-demo
python -m http.server 5173
```

Then open http://localhost:5173

## Structure

```
index.html      markup, meta, structured data
styles.css      design system (custom properties) + responsive rules
script.js       i18n dictionary, language switcher, nav, scroll reveal, form
assets/         SVG favicon and Open Graph image
robots.txt      crawl rules
sitemap.xml     sitemap with hreflang alternates
COVER-LETTER.md application letter (EN / RU / UZ)
```

## Notes on the demo

- The order form does not send anything — it validates and shows a confirmation. In production it posts to a Telegram bot or an email/CRM endpoint.
- Social links point to the platform roots; they are wired for real handles at build time.
- Product photography is represented by CSS gradient placeholders. Real photography is the single biggest driver of "premium" perception and is assumed to be supplied by the client (or quoted separately).
