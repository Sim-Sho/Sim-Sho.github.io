# SEO Follow-up Checklist

## GitHub Pages
- [x] Confirm `robots.txt` lists the root and app-level sitemaps (2026-12-12).
- [x] Confirm both sitemap URLs return HTTP 200 and all six app-sitemap URLs are reachable (2026-12-12).
- [ ] For any new localized page, update both sitemaps and verify its canonical URL, reciprocal `hreflang` links, and deployed HTTP 200 response.

## Google Search Console
- [x] Resubmit the app sitemap (`/sitemap.xml`) (2026-12-12).
- [ ] Recheck sitemap processing. Last observed status: "Could not fetch", 0 pages (2026-12-13). If it still fails, inspect the reported fetch error; avoid repeated submissions.
- [x] Confirm the English, Japanese, Korean, Simplified Chinese, and French app pages are indexed (2026-12-12).
- [x] Request indexing for `privacy-policy.html`; the live test says it is indexable (2026-12-13).
- [ ] Recheck whether `privacy-policy.html` has been indexed.
- [ ] Review Search performance (queries, impressions, and clicks) after data has accumulated.

## App Store Connect
- [x] Save Promotional Text for English, Korean, and Japanese.
- [ ] Add the remaining locale drafts when App Store Connect allows localization changes. Do not create a new app version without authorization.