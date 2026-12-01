# niveditjain.com

Plain HTML and CSS, served by GitHub Pages from `main`. Every push to `main` goes live in about a minute.

Posts are written by hand. See `CLAUDE.md`.

## Adding a post

1. Copy `posts/observing-is-where-engineering-starts/` to `posts/<slug>/`. In its `index.html`, set the title (in `<title>`, `<h1>` and `"headline"`), the description (`<meta name="description">`), the date (in `<time>`, `article:published_time`, `datePublished` and `dateModified`), the URL (`canonical`, `og:url`, `"url"`, `"mainEntityOfPage"`), and write the body.
2. Add a line for it at the top of the list in `index.html`.
3. Add a `<url>` for it in `sitemap.xml`.
4. Add an `<item>` for it at the top of `feed.xml`.
