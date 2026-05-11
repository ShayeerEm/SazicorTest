# Sazicor — Website

A modern, light-themed marketing site for Sazicor: a software studio offering
cloud / local hosting, application development, and web development across
Australia and Singapore.

## Structure

```
index.html        Home page (hero, services, approach, stack, work, FAQ, CTA)
services.html     Detailed services page (applications, web, hosting, care)
contact.html      Contact page with enquiry form
assets/
  css/styles.css  Design system (no framework — hand-written)
  js/main.js      Header scroll, mobile nav, reveal-on-scroll, form UX
  img/favicon.svg Brand favicon
```

## Local preview

The site is fully static. Open `index.html` directly in a browser, or:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Design notes

- Typography: Plus Jakarta Sans (display) + Manrope (body) + JetBrains Mono.
- Palette: warm off-white surfaces with an indigo → violet → cyan accent
  gradient used sparingly.
- No JavaScript framework. Animations are CSS-only plus a small
  IntersectionObserver for reveal-on-scroll.
- Fully responsive down to ~360px, with a mobile drawer nav.
- Respects `prefers-reduced-motion`.
