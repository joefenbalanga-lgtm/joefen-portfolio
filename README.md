# joefen-portfolio

Landing pages for Joefen's web services.

- `public/index.html` — Tagalog/Taglish page for Philippine small businesses
- `public/en/index.html` — English page for international clients

Static site served by a Cloudflare Worker (static assets only) at https://joefen.linista.app, deployed to the Linista Cloudflare account.

## Deploy

```
npx wrangler deploy
```

## SEO and sharing

- Each page has a canonical URL, `hreflang` links between `/` (Tagalog/Taglish) and `/en/` (English), Open Graph and Twitter tags, and JSON-LD (`Person`).
- `public/og-image.png` (1200×630) is the share preview image.
- `public/favicon.svg`, `public/favicon-32.png` and `public/apple-touch-icon.png` are the icons.
- `public/robots.txt` and `public/sitemap.xml` are for search engines. Update `lastmod` in the sitemap when the pages change.
