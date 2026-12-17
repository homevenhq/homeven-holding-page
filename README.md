# homeven.com holding page

The page homeven.com shows until the Homeven website launches: the website's opening frame held still (its paper,
the Homeven wordmark settling out of a soft blur) and an e-mail address. No script, no cookies or storage, no forms,
no analytics, and no request to any other site.

| File | What it is |
|---|---|
| index.html, 404.html | the page; 404.html is the same page with root-relative links, so any path shows it |
| styles.css | colours, wordmark size, curve and timing, taken from the website |
| paper.png | the website's paper texture |
| fonts/newsreader-400-latin.woff2 | Newsreader 400, Latin subset, under the SIL Open Font License (fonts/OFL.txt) |
| favicon.svg, favicon-32.png, apple-touch-icon.png | the website's icons |
| _headers | security headers for hosts that read this format (Cloudflare Pages, Netlify) |
| CNAME | the custom domain for GitHub Pages |

Nothing is built: any static host serves the folder as it is. The page carries its Content-Security-Policy in a meta
tag for hosts that do not read `_headers`.

Preview locally: `python3 -m http.server 3310 --directory .` and open http://localhost:3310.

The Homeven name and wordmark are the company's trademarks and are not licensed for reuse.
