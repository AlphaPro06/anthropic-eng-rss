# anthropic-eng-rss

Unofficial RSS / JSON feed for the [Anthropic Engineering blog](https://www.anthropic.com/engineering),
which does not publish a feed of its own.

A GitHub Actions cron job runs daily, scrapes the listing page, and publishes:

- **RSS 2.0** — `https://<you>.github.io/anthropic-eng-rss/rss.xml`
- **JSON Feed** — `https://<you>.github.io/anthropic-eng-rss/feed.json`
- A human-readable index at the site root.

Paste the RSS URL into any reader (Feedly, NetNewsWire, Miniflux, Inoreader …).

## How it works

`scraper.py` fetches `anthropic.com/engineering` and extracts posts, preferring the
page's embedded Next.js JSON and falling back to HTML link/date pattern-matching.
Engineering posts are currently served under `/research/` URLs but listed on
`/engineering`, so both paths are treated as engineering articles.

Output goes to `docs/` (served by GitHub Pages) and `data/posts.json` (parsed state).

## Run locally

```bash
python3 scraper.py      # no dependencies beyond the standard library
```

## Maintenance

If Anthropic changes the page markup, the scraper can silently stop finding new
posts. The workflow exits non-zero when **zero** posts parse, but a partial parse
won't fail loudly — check the site's "last updated / N posts" line periodically.

Content © Anthropic. This is a personal convenience tool and is not affiliated
with or endorsed by Anthropic.
