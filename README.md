# Mike's Tech Blog

Hugo source for [miketerrill.net](https://miketerrill.net/). Migrated from WordPress, with PaperMod, archived WordPress comments, and Giscus for new comments.

## Local preview

Requires [Hugo extended](https://gohugo.io/installation/) 0.158.0 or newer (the vendored PaperMod theme minimum).

```bash
hugo server -D
```

Then open http://localhost:1313/.

## Cloudflare Pages

Connect this repository and use:

| Setting | Value |
| --- | --- |
| Build command | `hugo --minify` |
| Output directory | `public` |
| Environment variable | `HUGO_VERSION=0.146.0` or latest Hugo extended |

Use latest Hugo extended in practice: PaperMod here requires 0.158.0 or newer.

`static/_redirects` maps old WordPress feed URLs to `/index.xml`.

## Comments

- Archived WordPress comments live in `data/comments/` and render on each post.
- New comments use [Giscus](https://giscus.app/) against `materrill/miketerrill-blog` (`Announcements`). Enable GitHub Discussions on this repo and install the Giscus app.
