# Search discoverability

Production canonical origin: https://gh-insights.vercel.app (the repository's configured website). The SEO setup does not change homepage body markup, styles, scripts or report behavior.

## Files and signals

| Signal | Location |
| --- | --- |
| Canonical URL, title and description | `public/index.html` |
| WebSite and WebApplication JSON-LD | `public/index.html` |
| Open Graph and X summary card | `public/index.html` |
| Crawl policy and sitemap discovery | `public/robots.txt` |
| Canonical public URLs | `public/sitemap.xml` |
| Mascot favicon and social preview | Existing PNG and ICO assets |

The homepage is the only public indexable HTML document currently represented by the sitemap. Insights, comparison and activity are interactive modes of that document; do not invent separate crawlable URLs or add individual developer reports, private information or API URLs to the sitemap. The API crawl rule reduces unnecessary crawler traffic; robots.txt is not an access-control or deindexing mechanism. The production API routes additionally send a noindex header when crawlers can access it.

The existing square mascot is reused for social previews (X summary format), not a new landscape marketing banner. No fake ratings, reviews, keyword stuffing, fabricated dates or unsupported search actions are included. Structured data describes the site and application; it does not promise a software rich result.

## Deployment verification

Run `npm run check` locally. After merging and deploying, verify:

```sh
curl -I https://gh-insights.vercel.app/
curl -i https://gh-insights.vercel.app/robots.txt
curl -i https://gh-insights.vercel.app/sitemap.xml
curl -I https://gh-insights.vercel.app/images/icon-192.png
curl -I https://gh-insights.vercel.app/images/github-cat-mascot.png
```

Confirm HTTP 200 for these public resources, XML and text MIME types, canonical consistency, crawlability, no unexpected noindex on the homepage, and working social preview images. Check the page source and use the [Schema Markup Validator](https://validator.schema.org/) and [Google Rich Results Test](https://search.google.com/test/rich-results). Inspect the homepage visually against the baseline and check deployment protection/headers. Preview deployments should not compete with production; use Vercel deployment protection or preview-only noindex settings rather than blocking the canonical production host.

Search Console is optional. Google can discover the canonical website from links and the robots.txt sitemap reference. Indexing, rankings, favicon and snippet selection are controlled by search engines and are not guaranteed. If the canonical domain changes, update the head metadata, schema identifiers, README link, sitemap and robots.txt together.

## References

- [Google sitemap guidance](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [Google site names](https://developers.google.com/search/docs/appearance/site-names)
- [Google favicon guidance](https://developers.google.com/search/docs/appearance/favicon-in-search)
