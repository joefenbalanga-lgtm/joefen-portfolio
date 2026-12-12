# joefen-portfolio

Landing pages for Joefen's web services.

- `public/index.html` — English page (default, for international clients)
- `public/tl/index.html` — Tagalog/Taglish page for Philippine small businesses
- `public/_redirects` — old `/en/` links go to `/`

Static site served by a Cloudflare Worker (static assets only) at https://joefen.linista.app, deployed to the Linista Cloudflare account.

## Deploy

Pushing to `main` deploys automatically through Cloudflare Workers Builds (Linista account). To deploy by hand instead:

```
npx wrangler deploy
```

## SEO and sharing

- Each page has a canonical URL, `hreflang` links between `/` (English, default) and `/tl/` (Tagalog/Taglish), Open Graph and Twitter tags, and JSON-LD (`Person`).
- `public/og-image.png` (1200×630) is the share preview image.
- `public/favicon.svg`, `public/favicon-32.png` and `public/apple-touch-icon.png` are the icons.
- `public/robots.txt` and `public/sitemap.xml` are for search engines. Update `lastmod` in the sitemap when the pages change.
