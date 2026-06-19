# The AI Adoption Playbook — COSYN

Standalone static landing page. No WordPress, no Elementor, no build step.

## Run / deploy

It's a single self-contained file. Just open or serve `index.html`:

```sh
# open locally
open index.html

# or serve it
python3 -m http.server 8000   # then visit http://localhost:8000
```

Deploy by dropping this folder onto any static host (Netlify, Vercel, Cloudflare
Pages, GitHub Pages, S3, plain nginx). `index.html` is the whole site.

## What's inside

- `index.html` — the entire page: markup, scoped CSS (`<style>`), and vanilla JS
  (`<script>`) for count-up animations, the mobile menu, and the contact form.

## Dependencies

- **Google Fonts (Raleway)** — loaded via `<link>` in `<head>`. Headings use system
  Georgia. The grain texture is inline SVG, so there are no image assets to host.
- Everything else is inline. No package manager, no framework.

## Before launch

The lead form (`#scanForm`) currently opens a pre-filled email via `mailto:` as a
fallback. Point it at a real backend (HubSpot / Tally / Formspree / your own
endpoint) by replacing the submit handler in the `<script>` at the bottom of
`index.html`.

## Source

Converted from the Elementor-ready build in
`../Website brand and UX review/COSYN AI Adoption Playbook - Elementor.html`
(WordPress/Elementor scaffolding stripped).
