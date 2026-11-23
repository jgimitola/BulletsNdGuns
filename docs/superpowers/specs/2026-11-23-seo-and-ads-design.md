# Search discoverability and AdSense ads: design

Date: 2026-11-23
Status: approved

## Intent

The user wants to experiment with ads, mainly to learn how ads are added to a web page. Revenue is
not the goal. Alongside that, the page should be easier to find and should preview well when
searched for or shared: metadata, correct HTML semantics, and the usual SEO groundwork.

Success:

- The game page carries complete metadata (description, social previews, structured data), has
  crawlable text that says what the game is, and serves `robots.txt` and a sitemap.
- With an AdSense publisher ID configured, the page reserves ad space at its edges, loads Google's
  ad script and fills ad units, without breaking the game or the server's security headers more
  than ads require.
- Without a publisher ID, the site looks and behaves exactly as it does today.
- A developer can preview the ad layout locally with placeholder boxes, before any AdSense
  approval.

## Current state

- `packages/client/index.html` has only `charset`, `viewport` and `<title>Bullets And Guns</title>`.
  `lang="es"` is fixed, although the UI picks Spanish or English at runtime
  (`packages/client/src/i18n/index.ts`, Spanish is the default). No favicon, no description, no
  Open Graph or Twitter tags, no structured data.
- No `robots.txt`, no sitemap.
- The page is a 4:3 `#stage` (Phaser canvas `#game` plus React overlay `#ui`) centred on a black
  `body` grid. `#stage` is `min(100vw, 100dvh * 4/3)` wide, so it fills the window height on wide
  screens (`packages/client/src/ui/styles.css`). Phaser scales with `Scale.FIT` to its parent.
- Almost all visible text is rendered by React into `#ui`; the menu already has an `<h1>`.
- The server (`packages/server/src/http/security-headers.ts`) sends a strict CSP:
  `default-src 'self'`, `script-src 'self'`, `connect-src 'self'`, `frame-ancestors 'none'`, plus
  `X-Frame-Options: DENY`, `COOP`/`CORP` `same-origin`, `Referrer-Policy: same-origin`. AdSense
  cannot load under it.
- Static files are served by `precompressed()` (prebuilt `.br`/`.gz`) and then `express.static`;
  unknown paths redirect to `/`.
- Live URL: `https://bulletsandguns-game.up.railway.app` (Railway subdomain). The user is not buying
  a domain for now.

## Constraint: no own domain

AdSense verifies and approves sites at the level of a domain the publisher controls, and `ads.txt`
must be served from the root of that domain. `up.railway.app` belongs to Railway, so on the current
URL the site will most likely never be approved and real ads will not fill: the ad slots will stay
empty. The user accepts this for the experiment. Everything is built so that pointing the config
at a custom domain later is the only change needed.

Search Console (for SEO) works on the subdomain through a URL-prefix property verified with an
HTML meta tag or file.

## Decisions from the user

- **Ads only locally.** The live Railway site ships with ads off: today's layout and CSP. The
  publisher ID is never committed; it is set only in a local env file (and could later be set in
  Railway's variables to turn ads on there without a code change).
- **No AdSense account yet.** There is no real publisher ID or slot IDs. Ad code is checked with
  placeholders and with a fake `ca-pub-` ID locally; the CSP is built from Google's AdSense CSP
  guidance and cannot be verified against real ad traffic. Checking it with a real ID in
  report-only mode is a documented follow-up, not part of this work.
- **The site owner is Jesús Imitola,** named as the responsible party in the privacy policy and
  as `author` in the JSON-LD. The contact email is a config value; which address goes there is
  the user's to confirm before the privacy page ships.
- **README refresh.** The README is outdated and is updated as part of this work (see below).

## Goals

1. Metadata: description, canonical URL, Open Graph and Twitter card tags with a preview image,
   theme colour, favicon set, web app manifest, and JSON-LD structured data describing the game.
2. HTML semantics: `<main>` landmark around the stage, correct `lang` kept in sync with the
   runtime locale, meaningful `<noscript>` content.
3. Crawlable content: two small static pages, `/acerca` (about the game: what it is, how to play,
   features, credits, link to play) and `/privacidad` (privacy policy, required by AdSense, covering
   accounts, cookies and Google's ad cookies). Linked from the game page.
4. `robots.txt` and `sitemap.xml` listing the game page and the static pages.
5. Ads: reserved ad space at the page edges (approach 2 below), AdSense script loaded only when a
   publisher ID is configured, ad units created by our code, CSP widened only when ads are on.
6. `ads.txt` served from the configured publisher ID, ready for a future domain.
7. Local preview: placeholder boxes in the ad slots, switched on by an env var.

## Non-goals

- No ads between matches, no interstitials, no rewarded ads, no ads over or inside the game area.
  The user ruled these out.
- No AdSense Auto ads (Google choosing placements).
- No H5 Games Ads program.
- No custom domain purchase or DNS work.
- No server-side rendering of the React UI.
- No English versions of the static pages (see "Calls made").
- No analytics.

## Anti-goals

- Ads that cover, overlap or sit inside `#stage`, or that a player could hit while aiming or
  clicking to shoot.
- Ads or Google scripts loading when no publisher ID is set, including in local dev.
- A CSP opened wider than AdSense needs, or opened at all when ads are off.
- Hidden keyword text or other tricks that break Google's search guidelines.
- Slowing the game's first load: the ad script must load async and never block Phaser or React.
- Refreshing or re-requesting ad units on screen changes (the UI is a single page; reloading ads
  per screen breaks AdSense policy).

## Approaches considered

1. **Ads in already-empty space.** Ad slots only where the 4:3 stage leaves black bars; the game
   never shrinks, and on screens without spare room no ads show.
2. **Always reserve the space.** Ad columns or banners are always part of the layout; the game
   shrinks to make room when needed. Ads are visible on every screen size.
3. **AdSense Auto ads.** One script, Google chooses placements. Least code, least control, may
   float ads over the game, teaches the least.

**Picked: 2**, by the user.

## Design

### Configuration

One source of truth for site settings, readable by the client build and the server:

- `SITE_URL`: canonical public URL (today the Railway URL). Used for canonical/OG URLs, sitemap,
  robots.
- `ADSENSE_CLIENT`: publisher ID (`ca-pub-…`). Unset means ads are fully off.
- Ad unit slot IDs for each slot (created in the AdSense dashboard).
- `ADS_PREVIEW` (dev only): show grey placeholder boxes labelled with the unit size instead of real
  ads, no Google script loaded.

How these reach Vite (HTML env replacement, `define`, a committed `.env.production`) and the server
(env vars via `config.ts`, or a shared module) is left to the builder, with two requirements: the
publisher ID and site URL are set in one place, and the server knows whether ads are on so it can
pick the CSP. The publisher ID is not committed (user decision): it comes from a git-ignored local env
file. Note that `npm run dev` serves `index.html` from Vite, not Express, so the server's CSP only
applies under `npm run build && npm start`; testing the ads CSP needs that path. A change of site URL needs a redeploy, as `docs/deployment.md` already says for
domain changes.

### Layout (approach 2)

`body` becomes a grid with ad areas around `#stage`. The stage keeps its 4:3 ratio and takes the
largest size that fits the space left after the ad areas.

```
 landscape                            portrait
+-------+-----------------+-------+   +-------------+
|  AD   |                 |  AD   |   |             |
| 160   |   #stage 4:3    | 160   |   |  #stage 4:3 |
|  x    |   (shrinks if   |  x    |   |             |
| 600   |   width short)  | 600   |   +-------------+
+-------+-----------------+-------+   | AD 320x100  |
                                      +-------------+
```

- **Landscape:** a 160×600 skyscraper in a column on each side, vertically centred. On 16:9
  screens at 720p and above the stage keeps today's size (1280×720 leaves exactly 160px per side);
  on 16:10 and 4:3 screens the stage gets narrower.
- **Portrait:** one 320×100 banner below the stage.
- Ad areas are only part of the layout when ads are on (publisher ID set or preview on). With ads
  off the layout is today's.
- Ad slots sit outside `#stage`, so Phaser's `Scale.FIT` and the `--px` unit of `#ui` keep working
  from the stage's size. A small gap separates ads from the stage so a click aimed at the game edge
  doesn't land on an ad.
- On landscape screens too short for 600px (landscape phones), the side units use a smaller
  vertical size; the builder picks the exact breakpoint and unit size from AdSense's supported
  sizes.
- Slots have fixed dimensions so nothing shifts when an ad fills or stays empty.

### Ad loading

- Each slot is an `<ins class="adsbygoogle">` with the publisher ID, slot ID and fixed size, in
  static markup in `index.html` or rendered once by our code at startup, never re-created on
  screen changes.
- Google's `adsbygoogle.js` loads `async` with the publisher ID, only when ads are on. Our bundled
  code (not an inline script) calls `adsbygoogle.push({})` once per slot, and only for slots that
  are displayed at the current orientation.
- Orientation change after load: slots already filled stay; a slot becoming visible for the first
  time is pushed then. No re-requests.
- Consent for EEA/UK/Swiss visitors comes from AdSense's own "Privacy & messaging" CMP, configured
  in the AdSense dashboard. No code beyond allowing its script in the CSP.

### Security headers

- With ads off, the CSP and the other headers stay exactly as today.
- With ads on, the CSP for HTML pages follows Google's AdSense CSP guidance
  (https://support.google.com/adsense/answer/16283098), which uses a per-response nonce with
  `'strict-dynamic'` for scripts. That means `index.html` is sent with a fresh nonce on each
  request instead of as a precompressed static file; other assets, including the static pages,
  keep the precompressed path and today's CSP. Frames, images and connections must allow Google's ad and
  consent origins.
- With no AdSense account yet, the origin list comes from Google's guidance and is checked locally
  with a fake publisher ID (Google's script still loads and requests). The follow-up, once a real
  ID exists: run with `Content-Security-Policy-Report-Only`, read the console for blocked origins,
  then enforce. `docs/ads.md` describes that step.
- `frame-ancestors 'none'` / `X-Frame-Options: DENY` stay: they restrict who frames us, not what we
  frame. `Referrer-Policy` and `COOP` are checked against AdSense's needs and only relaxed if ads
  fail without it.

### SEO and semantics

- `index.html`:
  - `<title>` stays "Bullets And Guns" with a short tagline appended.
  - `<meta name="description">` in Spanish.
  - `<link rel="canonical">`, Open Graph (`og:type=website`, `og:title`, `og:description`,
    `og:url`, `og:image` 1200×630, `og:locale=es_CO`, `og:locale:alternate=en_US`), Twitter
    `summary_large_image`.
  - `<meta name="theme-color">`, favicon (SVG plus PNG fallbacks and `apple-touch-icon`), a web app
    manifest.
  - JSON-LD `VideoGame` (name, description, url, genre, `playMode: MultiPlayer`, `gamePlatform: Web
    browser`, `applicationCategory: Game`, `operatingSystem: Any`, `inLanguage: ["es", "en"]`,
    author, image). In a `<script type="application/ld+json">`, which the CSP does not execute.
  - `<main>` wraps `#stage`; ad areas are `<aside>` elements labelled for assistive technology.
  - `<noscript>`: one paragraph on what the game is, plus links to `/acerca` and `/privacidad`.
  - A small, visible footer link row (Acerca · Privacidad) where it fits without touching the
    stage; the builder places it (inside the menu screen is fine).
- Runtime: `document.documentElement.lang` already follows the active locale (`applyLocale` in
  `packages/client/src/main.ts`); this only needs a test.
- Search Console: an optional config value for its verification meta tag; when set, `index.html`
  carries it.
- Preview image and icons are made from existing game art (`packages/client/public/assets/textures`).
- Static pages `/acerca` and `/privacidad`: plain HTML built by Vite as extra entry points (so they
  get hashed assets and precompression), styled to match the pixel arcade look, each with its own
  title, description, canonical and `<main>`/`<h1>`/`<h2>` structure. Served at clean URLs (no
  `.html`). Content in Spanish.
- `robots.txt`: allow all, disallow `/api/`, point to the sitemap. `sitemap.xml`: `/`, `/acerca`,
  `/privacidad`. Both need absolute URLs from `SITE_URL`.
- `ads.txt`: `google.com, pub-XXXX, DIRECT, f08c47fec0942fa0` from the configured publisher ID;
  404 when ads are off.

### Privacy policy facts (from the code)

- Accounts store email, nickname and a password hash (better-auth, email and password, no email
  verification).
- Each session stores the IP address and user agent; sessions expire after better-auth's default
  of 7 days.
- Self-service account deletion is disabled (`/delete-user` is in `DISABLED_PATHS`), so deletion
  happens on request by contact email.
- Guests store nothing server-side beyond the in-memory room state for the match.
- Local preferences (language, debug panel and toolbar state) live in the browser's
  `localStorage`.

### Documentation

- README refresh. The README still describes the game as "three levels" and leaves out accounts,
  the level editor, levels stored in the database, `/api/auth` and `/api/levels`, and the live
  URL. Update the description, the server part of the architecture, the env var list (new ad and
  site settings), and the Authors section: Jesús Imitola as author and maintainer, with Santiago
  Guerrero and Julio Mendoza credited for the original university version.
- A short section in `docs/deployment.md` (or a new `docs/ads.md`): how to set the publisher ID and
  slot IDs, how to preview locally, what changes in the CSP, the domain limitation, and the steps
  in the AdSense and Search Console dashboards.

## Calls made (not asked)

- Spanish-only static pages and metadata, matching the game's default locale and its Colombian
  audience; English metadata appears only as `og:locale:alternate`.
- Portrait gets one banner below the stage, not one above and one below.
- 160×600 skyscrapers for landscape.
- Ads off unless a publisher ID is set; preview placeholders behind a separate dev flag.
- Nonce-based CSP as Google recommends, over a hand-made host allowlist.
- README Authors wording: maintainer plus credit for the original co-authors.
- Static pages at `/acerca` and `/privacidad`.
- Ads only on the game page. `/acerca` and `/privacidad` carry no ads, keep today's CSP and the
  precompressed path; the privacy policy says ads and Google's cookies are on the game page.

## Left to the builder

- How config reaches Vite and the server.
- Exact grid CSS, breakpoints and the small-landscape unit size.
- How `index.html` gets its per-request nonce (template at startup, string replace per request).
- Final CSP origin list, found with report-only.
- Static page styling, copy, and icon/preview-image production.
- Tests: config parsing, CSP selection (ads on/off), robots/sitemap/ads.txt output, locale-to-`lang`
  sync. Layout is checked by running the app in a browser at a few window sizes.
