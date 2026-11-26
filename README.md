# Oseni Lawal Abiodun — Portfolio

Single-page portfolio made with HTML5, CSS custom properties, and vanilla JavaScript. Optional CDN fonts, Lucide, GSAP, and ScrollTrigger enhance the page; core content remains usable without them.

## Run locally
Open `index.html` in a browser or serve this directory with any static file server. No build step or package installation is needed.

## Replace placeholders
- Replace `standard.png` with your professional portrait or update its `src` in `index.html`.
- Replace `REPLACE_WITH_EMAIL` and the LinkedIn, GitHub, and WhatsApp placeholder URLs in `index.html`.
- Update project information in the `PROJECTS` array at the top of `js/main.js`. Current projects are explicitly labelled as concepts or work in progress; no deployment claims or metrics are invented.
- Replace certificate placeholders in the credentials section as you have previews available.
- Update the canonical URL and Open Graph metadata in `index.html` before publishing.

## Contact form
The form validates name, email, subject, and message in the browser. It does not send or store data. Connect a backend or form service in the form submit handler in `js/main.js` to enable delivery. Until connected, the page reports this and provides the email link.

## Files
- `index.html` — page content and accessible project modal
- `css/styles.css` — design tokens, responsive layout, and motion styling
- `js/main.js` — navigation, interactions, modal, validation, and optional animation
- `standard.png` — supplied portrait placeholder
