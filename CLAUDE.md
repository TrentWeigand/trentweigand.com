# Notes for Claude

- Static site in `public/`. Plain HTML/CSS, no framework, no build step, no JavaScript (CSP sets `script-src 'none'`). Keep it that way unless Trent asks.
- The header, nav, contact band and footer are repeated on every page. Change them on all pages together.
- Style: navy / cream / brass, Cormorant Garamond headings, Inter body. Reuse classes from `assets/css/site.css`.
- OPSEC: do not add details about Trent's military service (unit, role, location, deployments, unit sizes, courses, awards). Keep the site free of it unless Trent explicitly asks.
- Don't name internal employer systems (e.g. EPIC, Salesforce) on the public site.
- Contact address is trent@trentweigand.com. Don't publish a personal email or phone number.
- Work on a branch, open a PR, and let Trent merge. Never push to `main`.
