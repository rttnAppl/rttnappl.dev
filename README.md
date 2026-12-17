# rttnappl.dev

Landing page for rttnAppl — solving. crushing. building. Reality is our playground.

Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Files

| File | What it is |
|---|---|
| `index.html` | The page. The wordmark is drawn on a `<canvas>` as ~3,000 characters that scatter from the pointer (or a finger, or phone tilt) and spring back. |
| `404.html` | "reality not found" page, served by GitHub Pages for any missing URL. |
| `favicon.svg`, `apple-touch-icon.png` | Browser tab and iPhone home-screen icons. |
| `og.png` | 1200×630 preview image used when the link is shared (WhatsApp, iMessage, Slack, LinkedIn…). |
| `og-generator.html` | Draws `og.png` in Geist Mono. Open https://rttnappl.dev/og-generator.html, right-click the image → Save image as… `og.png`, upload it here. Not linked from the site and marked noindex. |
| `CNAME` | Tells GitHub Pages the custom domain is `rttnappl.dev`. Don't delete it. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll processing. |

## Edit the words

All copy is in `index.html` between `<header>` and `</footer>`. The wordmark text is in the script: search for `fillText`.

## Preview locally

Open `index.html` in a browser. Phone tilt only works over HTTPS, so test that on the live site.

## Share preview caching

Apps keep the first preview they fetch for days. After changing `og.png`, refresh LinkedIn with its Post Inspector and Facebook/Messenger with the Sharing Debugger; WhatsApp and iMessage update on their own over time.

## Behaviour notes

- Wide screens (canvas ≥ 640 px): one-line wordmark, 9 px grid, 110 px push radius.
- Narrow screens: two lines (rttn / Appl), 7 px grid, 70 px radius, plus an "enable tilt" button on touch devices. iPhones ask for motion permission when it's pressed.
- The animation sleeps once the letters settle and pauses when the tab is hidden, so it costs no battery at rest.
- With "Reduce motion" turned on, the wordmark is drawn still and doesn't react.
- Without JavaScript, a plain-text wordmark is shown instead.

## Hosting

GitHub Pages from the `main` branch, root folder. DNS at Namecheap:

| Type | Host | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |
| CNAME | www | rttnappl.github.io. |

Email forwarding for hello@rttnappl.dev is separate (Namecheap Mail Settings) and is not affected by these records.
