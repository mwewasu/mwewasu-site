# mwewasu.com

Mwewa Su's portfolio site. Plain HTML, no build step.

- `index.html` – the whole page (projects, events, writing, about, contact)
- `mwewa.webp` – headshot
- `_headers` – security headers for Cloudflare

**Events:** each event is a `<div class="ev" data-date="YYYY-MM-DD" data-p="ms|cb">` block in `index.html`. Past dates hide themselves; the list shows the next 6.

Changes pushed to `main` go live automatically through Cloudflare.
