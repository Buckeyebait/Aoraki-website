# Aoraki Creations website

The marketing site for **Aoraki Creations**, custom websites (and ads) for small businesses across the US. Live at **https://aorakicreations.com**.

It's a plain website: HTML, CSS, and a little JavaScript. Nothing to install, no build step. Open `index.html` in any browser and it works.

---

## How it goes live

GitHub Pages serves the `main` branch of this repo at the custom domain in `CNAME`. Push to `main` and the live site updates within a minute or two.

---

## Where leads go

Every contact point (the form, the buttons, the footer) goes to **aorakicreations@gmail.com**. The process is email-first: no calls required.

To change the address, update it in two places: `index.html` and `CONTACT_EMAIL` in `scripts/main.js`.

---

## Get form messages straight to your inbox (optional)

By default the form opens the visitor's email app, pre-filled and addressed to you. To receive submissions without that popup:

1. Make a free form at [formspree.io](https://formspree.io). They give you a URL.
2. Paste it into `FORM_ENDPOINT` in `scripts/main.js`.
3. Push to `main`.

---

## Common edits

All the words live in `index.html`. Search for the text you see on the page and change it.

- **Prices:** the "PRICING" section.
- **Services / process / about copy:** find the section by its heading.
- **Voice rule:** no em or en dashes in site copy.

---

## File map

| File | What it is |
|---|---|
| `index.html` | The whole page; all the words live here |
| `styles/main.css` | Colors, fonts, layout, the dark look (design tokens at the top in `:root`) |
| `scripts/main.js` | Mobile menu, scroll reveals, hero starfield, contact form |
| `assets/aoraki-logo.png` | The logo, used in the nav, footer, and ads section |
| `assets/favicon.png` | The browser tab icon |
| `assets/work/` | Site screenshots, kept for a future Work section |
| `CNAME` | The custom domain for GitHub Pages |
