# Oseni Lawal Abiodun — Portfolio

![Portfolio preview](assets/og-image.png)

**Live site:** https://lawally-web.github.io/Portfolio/

A premium single-page portfolio for an AI Automation Engineer, Agentic AI Developer and Software Solutions Builder. It showcases automation systems, business software and frontend work, with smooth scroll animations and case studies that open in-page.

## Featured projects

HomeLink (AI real estate support agent), Jendol Management System, ThriftFlow Lite, AZERMA Labs, SKYCAST (weather dashboard) and the KAYED Financial Management Pilot.

## Built with

- HTML5, CSS3 (custom properties, grid, flexbox) and vanilla JavaScript (ES6+)
- GSAP and ScrollTrigger for animation, Lucide icons, Google Fonts
- No framework and no build step. The content stays readable if the CDN scripts fail to load.
- Accessible and responsive: keyboard navigation, visible focus states, reduced-motion support, mobile-first layout

## Run locally

Open `index.html` in a browser, or serve the folder with any static server, for example `python -m http.server 8000`. All paths are relative, so the site also works at the GitHub Pages `/Portfolio/` sub-path.

## Edit the site

- **Details and links:** edit the `SITE CONFIG` object at the top of `js/main.js` (contact details, social links, availability, site URL, SKYCAST live URL, asset paths).
- **Projects:** the `PROJECTS` array just below it holds each project's description and case study.
- **Link preview:** keep the canonical and Open Graph tags in `index.html` in sync with `SITE_URL`.

## Project structure

```
index.html
css/styles.css
js/main.js
assets/
  hero/            hero image (JPEG, with PNG fallback)
  projects/        SKYCAST and KAYED screenshots
  certificates/    certificate images
  og-image.png     1200 × 630 link preview
```

## Contact

Email: lawally243@gmail.com · [LinkedIn](https://www.linkedin.com/in/awwal-biodun) · [GitHub](https://github.com/lawally-web)

© Oseni Lawal Abiodun. All rights reserved.