# STAL IT Ltd website concept

Static, multi-page frontend. Open `index.html` directly or serve this folder with any static web server, such as `python3 -m http.server 8000`. No build step or backend is required.

## Included

- 49 independent HTML pages with shared navigation, footer, responsive components and metadata.
- Interactive eight-step quotation planner. Example rules live in `assets/js/pricing-config.js`; drafts remain in browser local storage. Print from the summary step.
- Responsive design, keyboard-operable navigation, accessible form labels, focus states and reduced-motion support.
- `robots.txt` and `sitemap.xml`.

## Before publication

The source website was unreachable during development. The S. mark, service descriptions and visual dashboard are original demonstration assets, not verified STAL IT Ltd branding or client work. Obtain the approved logo and verify offerings, contact details, team information, commercial pricing, policies, projects and outcomes. Replace or approve the demonstration content accordingly. The contact form currently validates locally and **does not send**. The quote tool uses illustrative GBP figures and is **not a binding quotation**. Review canonical URLs and domain configuration before launch.

## Backend integration

Use each HTML page as a template or CMS view. Extract the common header and footer, then populate service, industry and editorial content from verified records. Replace the contact form handler with a secure endpoint, server-side validation, spam protection and a privacy-reviewed data flow. Recalculate quote prices server-side using approved rules; never trust browser totals. Store approved quotes and consent records in the future backend. Add authorised portfolio and case-study images with alt text and measured outcomes.

## Testing notes

Generated all 49 routes and inspected relative links programmatically. Browser visual and cross-browser testing should be completed before live publication. No Lighthouse or Core Web Vitals score is claimed.
