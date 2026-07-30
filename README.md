# SnapSheet — landing page

**Screenshot any table, chart, or receipt → get a clean spreadsheet.**

Validation / waitlist landing page for **SnapSheet**, a Chrome extension (in early access) that turns visual data on your screen into structured data you can actually use.

## What SnapSheet does

Numbers are often trapped inside images, charts, PDFs, dashboards, and receipts — copy-paste doesn't work, so people retype them by hand (slow, error-prone). SnapSheet fixes that:

1. **Snap** — drag to select any table, chart, or receipt on your screen.
2. **Read** — a vision AI model reads the rows, columns, and numbers (aligned and labelled, not mangled like OCR).
3. **Export** — one click to **CSV, Excel, or JSON**. Copy it, or drop it straight into your sheet.

## This repo

A single self-contained `index.html` — no build step, no dependencies. Just static HTML/CSS/JS.

- Light + dark theme (respects the visitor's OS preference)
- Animated "screenshot → spreadsheet" hero demo
- Waitlist email capture (hero + footer)

### Wire up the waitlist

The form currently shows a success state without saving emails. To capture real signups, create a free form on [Tally](https://tally.so) or [Formspree](https://formspree.io), then in `index.html` set:

```js
const ENDPOINT = "https://your-form-endpoint";
```

### Deploy

Static hosting — any of these work free:

- **Cloudflare Pages** — connect this repo, auto-deploys on every push, free custom domain + SSL.
- **GitHub Pages** — enable Pages on the repo, serves from the root.
- **Netlify / Vercel** — drag-and-drop or connect the repo.

## Status

Pre-launch. This page collects waitlist interest to validate demand before the extension MVP is built.
