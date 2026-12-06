# trentweigand.com

Personal site for Trent Weigand: a portfolio, analytics write-ups and a podcast page.
Hand-built static HTML and CSS, deployed on Cloudflare from this repo. No build step and no JavaScript.

## Structure

```
public/                 everything Cloudflare serves
  index.html            home
  work/                 project list + one folder per project write-up
  podcast/              podcast page (episode template in an HTML comment)
  about/                short bio, education, recognition
  404.html              not-found page
  assets/css/site.css   all styles
  assets/img/           images (headshot goes here)
  _headers              security headers (CSP etc.)
  robots.txt, sitemap.xml, favicon.svg
wrangler.jsonc          Cloudflare deploy config
```

## How changes go live

1. Create a branch from `main` and make your edits.
2. Push the branch and open a pull request. Cloudflare builds a preview URL for it.
3. Check the preview, then merge. Cloudflare deploys `main` to production automatically.

Never push straight to `main`.

## Preview locally

Any static server works, for example the VS Code Live Server extension on `public/`, or:

```bash
npx wrangler dev        # serves public/ the same way Cloudflare does
```

## Common edits

- **Add a project:** copy `public/work/savings-tracker/` to a new folder, edit it, add a card to `public/work/index.html`, and add the URL to `public/sitemap.xml`.
- **Add a podcast episode:** follow the template comment in `public/podcast/index.html`. Spotify embeds also need `https://open.spotify.com` added to `frame-src` in `public/_headers`.
- **Add the headshot:** save it as `public/assets/img/headshot.jpg` and replace the placeholder `<div class="photo">` with `<div class="photo"><img src="/assets/img/headshot.jpg" alt="Trent Weigand"></div>`.
