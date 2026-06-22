# Dynacorpworld Inc. — Website

A clean, modern static marketing site for Dynacorpworld Inc., a digital engineering studio.

## Structure

```
dynacorpworld-site/
├── index.html          # The full page
├── css/
│   └── styles.css      # All styles
├── assets/
│   └── hero-team.jpg   # Hero image
├── README.md
├── LICENSE
└── .gitignore
```

## Run locally

It's a static site — no build step. Open `index.html` directly in a browser, or serve it:

```bash
# Python
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Sections

Home (hero + stats), About, Services, Featured Projects (filterable), Process, Testimonials, FAQ (accordion), Contact (form with client-side validation), and footer.

## Notes

- The contact form validates input but does not yet send. Connect it to a backend or a service like [Formspree](https://formspree.io) to deliver messages.
- Placeholder content (client names, testimonials, project details, contact info) should be replaced with the real thing.

## Deploy

Works on any static host — GitHub Pages, Netlify, Vercel, Cloudflare Pages. For GitHub Pages, push to `main` and enable Pages in the repo settings (source: `main`, root).
