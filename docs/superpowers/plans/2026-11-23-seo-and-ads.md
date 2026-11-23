# Search Discoverability and AdSense Ads Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give the game page complete search and social metadata, crawlable about/privacy pages,
robots and sitemap, and an opt-in AdSense setup (side rails on landscape, a banner on portrait)
that is off unless a publisher ID is configured.

**Architecture:** SEO is build-time: `index.html` and two static pages use Vite's `%VITE_*%` env
replacement from a committed `packages/client/.env`, and a small Vite plugin emits `robots.txt` and
`sitemap.xml` and refuses builds with missing values. Ads are run-time: when `ADSENSE_*` env vars
are set, the server serves `index.html` per request with a fresh CSP nonce, Google's loader tag and
a `<meta name="bng-ads">` carrying the ad config; the client reads that meta, reserves the ad areas
and pushes each slot once when it becomes visible.

**Tech Stack:** TypeScript, Vite 8, React 19 (existing UI), Express 5, zod 4, Vitest 5.

**Spec:** `docs/superpowers/specs/2026-11-23-seo-and-ads-design.md`

## Global Constraints

- Ads off by default: no `ADSENSE_CLIENT` means no Google script, no ad DOM, today's CSP and today's
  layout. The live Railway deploy ships with ads off; the publisher ID is never committed.
- No ads between matches, no interstitials, no Auto ads, nothing over or inside `#stage`.
- Ad units are pushed once each and never re-requested on screen changes.
- Ad sizes: rails 160×600 (120×240 when the window is shorter than 640px), portrait banner 320×100.
- Static pages and metadata are in Spanish only; `og:locale` `es_CO`, `og:locale:alternate` `en_US`.
- Site owner / JSON-LD author: `Jesús Imitola`.
- `/acerca/` and `/privacidad/` never carry ads and always get today's CSP.
- No inline executable scripts anywhere (JSON-LD `application/ld+json` is data, allowed).
- New code follows the repo's style: comments say why, not what; Prettier; ESLint clean.

## Review Focus

1. Window rotated or resized after load: a slot that becomes visible is pushed exactly once, slots
   already pushed are not pushed again, and the stage never overlaps an ad. (Task 5 test
   `slotsToPush`.)
2. Half-configured ads env (`ADSENSE_CLIENT` without slot IDs, malformed IDs, stray whitespace):
   the server refuses to start with a message naming the variable, rather than running with ads
   half on. (Task 3 tests.)
3. Ads on but the client is not built (no `dist/index.html`): the server still starts and `/`
   falls through to today's "Client build not found" response. (Task 4 test.)
4. The ad config JSON survives the HTML attribute round trip (quotes escaped by the server, read
   back by the client). (Task 4 and Task 5 tests share the fixture.)
5. A site URL written with a trailing slash produces no `//` in robots, sitemap or canonical URLs.
   (Task 1 test.)

---

### Task 1: Site files plugin, metadata and icons

**Files:**
- Create: `packages/client/src/build/site-files.ts`
- Create: `packages/client/.env` (committed)
- Create: `packages/client/public/favicon.svg`, `apple-touch-icon.png` (180), `icon-192.png`,
  `icon-512.png`, `og-image.png` (1200×630), `site.webmanifest`
- Modify: `packages/client/vite.config.ts` (add plugin `siteFiles()`)
- Modify: `packages/client/index.html`
- Modify: `packages/client/src/vite-env.d.ts`
- Test: `packages/client/test/site-files.test.ts`

**Interfaces:**
- Produces: `SITE_PATHS: readonly string[]` (`['/', '/acerca/', '/privacidad/']`),
  `REQUIRED_SITE_ENV: readonly string[]` (`['VITE_SITE_URL', 'VITE_CONTACT_EMAIL']`),
  `siteOrigin(url: string): string` (no trailing slash),
  `robotsTxt(siteUrl: string): string`, `sitemapXml(siteUrl: string, paths: readonly string[]): string`,
  `missingSiteEnv(env: Record<string, string | undefined>): string[]`,
  `unreplacedPlaceholders(html: string): string[]` (each distinct `%VITE_…%` left in the HTML).
- Task 2 adds its pages to Vite's inputs; this plugin's checks then cover them too.

- [ ] **Step 1: Write the failing tests** in `packages/client/test/site-files.test.ts`:

```ts
const SITE = 'https://bng.example.com';
test('robots allows all, keeps crawlers off the API and points at the sitemap', () => {
  expect(robotsTxt(SITE)).toBe(
    'User-agent: *\nDisallow: /api/\nSitemap: https://bng.example.com/sitemap.xml\n',
  );
});
test('a trailing slash on the site URL never doubles', () => {
  expect(robotsTxt(`${SITE}/`)).toBe(robotsTxt(SITE));
  expect(sitemapXml(`${SITE}/`, SITE_PATHS)).toBe(sitemapXml(SITE, SITE_PATHS));
  expect(sitemapXml(`${SITE}/`, SITE_PATHS)).not.toMatch(/[^:]\/\//);
});
test('the sitemap lists every page', () => {
  const xml = sitemapXml(SITE, SITE_PATHS);
  expect(xml.startsWith('<?xml version="1.0" encoding="UTF-8"?>\n')).toBe(true);
  expect(xml).toContain('<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">');
  for (const path of ['/', '/acerca/', '/privacidad/'])
    expect(xml).toContain(`<url><loc>${SITE}${path}</loc></url>`);
});
test('missing and blank env values are reported', () => {
  expect(missingSiteEnv({ VITE_SITE_URL: SITE, VITE_CONTACT_EMAIL: ' ' })).toEqual(['VITE_CONTACT_EMAIL']);
  expect(missingSiteEnv({ VITE_SITE_URL: SITE, VITE_CONTACT_EMAIL: 'a@b.co' })).toEqual([]);
});
test('placeholders Vite left unreplaced are found once each', () => {
  expect(unreplacedPlaceholders('<a href="%VITE_SITE_URL%/">%VITE_SITE_URL% %VITE_X%</a>')).toEqual([
    '%VITE_SITE_URL%', '%VITE_X%',
  ]);
  expect(unreplacedPlaceholders('<p>100% fun</p>')).toEqual([]);
});
```

- [ ] **Step 2: Run** `npx vitest run --project @bng/client test/site-files.test.ts`. Expected: FAIL,
  module not found.

- [ ] **Step 3: Implement `packages/client/src/build/site-files.ts`** with the interfaces above. No
  `lastmod` in the sitemap (builds stay reproducible). Placeholder pattern: `/%VITE_[A-Z0-9_]+%/g`.

- [ ] **Step 4: Run the test again.** Expected: PASS.

- [ ] **Step 5: Add `siteFiles()` to `vite.config.ts`** (before `precompress()` in `plugins`). It
  reads env with `loadEnv(mode, config.root, 'VITE_')` in `configResolved`, and:
  - throws `Missing env in packages/client/.env: <names>` when `missingSiteEnv` is non-empty;
  - in `transformIndexHtml`, for the root `index.html` only, injects
    `<meta name="google-site-verification" content="…">` into `<head>` when
    `VITE_GOOGLE_SITE_VERIFICATION` is non-blank;
  - in `generateBundle` (build only), emits `robots.txt` and `sitemap.xml` as assets, and calls
    `this.error` listing the file and placeholders for any `.html` asset where
    `unreplacedPlaceholders` is non-empty.

- [ ] **Step 6: Create `packages/client/.env`** (committed; `.env*.local` stays ignored):

```
# Public site settings, baked into the HTML at build time. Change and redeploy after a domain change.
VITE_SITE_URL=https://bulletsandguns-game.up.railway.app
VITE_CONTACT_EMAIL=<address the user gave for the privacy page>
# Search Console's HTML-tag verification token, when there is one.
VITE_GOOGLE_SITE_VERIFICATION=
```

  Ask the user for the contact address if it is not in the conversation. Never fill in an address
  they haven't confirmed. Add `VITE_SITE_URL`, `VITE_CONTACT_EMAIL`,
  `VITE_GOOGLE_SITE_VERIFICATION` and `VITE_ADS_PREVIEW` (Task 5) to `ImportMetaEnv` in
  `vite-env.d.ts`, each with a one-line comment.

- [ ] **Step 7: Rewrite `packages/client/index.html`** with these fixed values:
  - `<html lang="es">` (runtime sync already exists in `applyLocale`, `src/main.ts`).
  - `<title>Bullets And Guns · Plataformas y disparos multijugador</title>`
  - description (also `og:description`, `twitter:description`): `Juego de plataformas multijugador
    en el navegador: corre, salta y dispara contra tus amigos, recoge monedas y crea tus propios
    niveles. Gratis y sin descargas.`
  - `<link rel="canonical" href="%VITE_SITE_URL%/">`; `og:type` `website`, `og:site_name`
    `Bullets And Guns`, `og:title` `Bullets And Guns`, `og:url` `%VITE_SITE_URL%/`, `og:image`
    `%VITE_SITE_URL%/og-image.png` with `og:image:width` 1200, `og:image:height` 630 and
    `og:image:alt`, `og:locale` `es_CO`, `og:locale:alternate` `en_US`; `twitter:card`
    `summary_large_image`.
  - `<meta name="theme-color" content="#14182b">`; icons: `favicon.svg` (`type="image/svg+xml"`),
    `apple-touch-icon.png`, `<link rel="manifest" href="/site.webmanifest">`.
  - JSON-LD `<script type="application/ld+json">`: `@context` `https://schema.org`, `@type`
    `VideoGame`, `name`, `description` (same text), `url` `%VITE_SITE_URL%/`, `image`, `genre`
    `["Plataformas", "Disparos"]`, `playMode` `MultiPlayer`, `gamePlatform` `Navegador web`,
    `applicationCategory` `Game`, `operatingSystem` `Any`, `inLanguage` `["es", "en"]`, `author`
    `{ "@type": "Person", "name": "Jesús Imitola" }`, `offers` price `0`.
  - `<div id="stage">` becomes `<main id="stage">` (CSS targets the id; nothing else changes).
  - `<noscript>`: one Spanish paragraph saying what the game is and that it needs JavaScript, with
    links to `/acerca/` and `/privacidad/`, styled readable on the black background.
  - Drop `og:url` duplicates; no keywords meta (search engines ignore it).

- [ ] **Step 8: Make the icons and preview image.** `favicon.svg`: a 16×16-grid pixel-art bullet
  or crosshair drawn with `<rect>`s in the game palette (`#ffd23f`, `#b0533c`, `#14182b`),
  `shape-rendering="crispEdges"`. PNG icons: rasterize the SVG at 180/192/512 px. `og-image.png`:
  1200×630, game title in Press Start 2P over a scene built from
  `public/assets/textures` art, on navy. Use the Playwright MCP browser on a throwaway HTML file in
  the scratchpad (`browser_resize` then `browser_take_screenshot`), and commit only the PNGs.
  `site.webmanifest`: `name` `Bullets And Guns`, `short_name` `BnG`, `start_url` `/`, `display`
  `fullscreen`, `background_color` `#000000`, `theme_color` `#14182b`, icons 192 and 512.

- [ ] **Step 9: Verify.** Run `npm run build -w @bng/client`. Expected: success; `dist/robots.txt`
  and `dist/sitemap.xml` match the tests' format with the Railway URL; `grep -c "%VITE_" dist/index.html`
  prints `0`. Temporarily blank `VITE_CONTACT_EMAIL`, rebuild. Expected: fails naming it. Restore
  it. Then run `npm test`, `npm run lint` and `npm run typecheck`. Expected: all pass.

- [ ] **Step 10: Commit** `feat(seo): page metadata, structured data, icons, robots and sitemap`.

### Task 2: About and privacy pages, menu links

**Files:**
- Create: `packages/client/acerca/index.html`, `packages/client/privacidad/index.html`
- Create: `packages/client/src/pages/page.css`
- Modify: `packages/client/vite.config.ts` (`build.rolldownOptions.input`)
- Modify: `packages/server/src/http/precompressed.ts:51` (directory index)
- Modify: `packages/client/src/ui/screens/MenuScreen.tsx`, `packages/client/src/ui/styles.css`,
  `packages/client/src/i18n/locales/es.ts`, `en.ts`
- Test: `packages/server/test/precompressed.test.ts`

**Interfaces:**
- Consumes: Task 1's `siteFiles()` checks (the new pages get the placeholder check for free).
- Produces: pages served at `/acerca/` and `/privacidad/` (trailing slash; `express.static`
  already redirects `/acerca` to `/acerca/`).

- [ ] **Step 1: Write the failing test.** In `precompressed.test.ts`'s `beforeAll`, add
  `dist/acerca/index.html` (a page repeated long enough to compress) with `.br` and `.gz` copies,
  then:

```ts
test('directory pages are served compressed from their index.html', async () => {
  const res = await get('/acerca/', { 'Accept-Encoding': 'br' });
  expect(res.status).toBe(200);
  expect(res.headers['content-encoding']).toBe('br');
  expect(res.headers['content-type']).toMatch(/text\/html/);
});
```

- [ ] **Step 2: Run** `npx vitest run --project @bng/server test/precompressed.test.ts`. Expected:
  the new test FAILS (no `content-encoding`).

- [ ] **Step 3: In `precompressed()`, map any path ending in `/` to `path + 'index.html'`** instead
  of special-casing `/` only.

- [ ] **Step 4: Run the test again.** Expected: PASS, and the existing tests still pass.

- [ ] **Step 5: Add both pages as Vite inputs**: `main`, `acerca` and `privacidad`, resolved with
  `fileURLToPath(new URL('…', import.meta.url))`.

- [ ] **Step 6: Write the pages.** Each one has `lang="es"`, its own `<title>`
  (`Acerca de Bullets And Guns`, `Privacidad · Bullets And Guns`), meta description,
  `<link rel="canonical" href="%VITE_SITE_URL%/acerca/">` (or `/privacidad/`), the same icons and
  theme color as the game, and a `<header>` with a link back to `/` ("Jugar"). Content goes in
  `<main>` with one `<h1>` and `<h2>` sections, plus a `<footer>` linking both pages. Each page loads
  `/src/pages/page.css` with a `<link>`. That file `@import`s `@fontsource/press-start-2p` and
  `@fontsource/tiny5`, and gives a readable pixel arcade look: navy background, white text, Tiny5
  body text, Press Start 2P headings, max width about 70ch.
  - `/acerca/`: what the game is (online multiplayer platformer-shooter for 2 or more players;
    rooms; coins, enemies, the portal, levels), how to play (controls copied from
    `howToPlay.*` in `es.ts`), features (accounts, level editor, custom levels and playlists), and
    credits (from `credits.*` in `es.ts`). Credits: author and maintainer Jesús Imitola, with the
    original university version by Jesús Imitola, Santiago Guerrero and Julio Mendoza.
  - `/privacidad/`: a dated page ("Última actualización: <date of the commit>"). It names the
    responsible party (Jesús Imitola, contact `%VITE_CONTACT_EMAIL%` as a `mailto:` link) and cites
    Ley 1581 de 2012. Then, in order:
    - **What is stored:** accounts store email, nickname and a password hash. Each session stores
      the IP address and browser (user agent) and expires after 7 days. Guests store nothing on the
      server beyond the match in memory. The browser's `localStorage` keeps language, nickname and
      editor preferences.
    - **Why:** to run accounts, sessions, rate limits and matches.
    - **No selling or sharing:** data is not sold or shared.
    - **Deletion:** by email request, since there is no self-service deletion.
    - **Ads:** the game page may show Google AdSense ads. Google and its partners use cookies to
      serve and measure them. Link `https://policies.google.com/technologies/ads` and
      `https://adssettings.google.com`. Visitors in the EEA, UK and Switzerland are asked for
      consent through Google's consent message.
    - **Changes:** later changes are posted on this page.

- [ ] **Step 7: Add the menu links.** Add i18n keys `menu.about` (`Acerca del juego` /
  `About the game`) and `menu.privacy` (`Privacidad` / `Privacy`). Render them in `MenuScreen` as
  plain `<a href="/acerca/">` and `<a href="/privacidad/">` in a small text row at the bottom of the
  menu screen, styled in `styles.css`. The row must not overlap the brick strip buttons at 800×600
  or at the smallest stage size.

- [ ] **Step 8: Verify.** `npm run build -w @bng/client` succeeds and writes `dist/acerca/index.html`
  and `dist/privacidad/index.html` with `.br`/`.gz` copies. Run `npm run build && npm start`
  (NODE_ENV=development in a root `.env.local`), then open `/acerca`, `/privacidad` and the menu in
  the Playwright browser. Expected: the redirect to the trailing-slash URL works, pages render
  styled, the menu links work, and the console shows no CSP errors. `npm test`, `npm run lint` and
  `npm run typecheck` pass.

- [ ] **Step 9: Commit** `feat(seo): about and privacy pages linked from the menu`.

### Task 3: Ad config in shared types and server config

**Files:**
- Create: `packages/shared/src/ads.ts` (export from `packages/shared/src/index.ts`)
- Modify: `packages/server/src/config.ts`
- Test: `packages/server/test/config.test.ts`

**Interfaces:**
- Produces (shared):

```ts
export interface AdsenseConfig {
  /** Publisher ID, `ca-pub-` plus 16 digits. */
  client: string;
  /** Ad unit IDs from the AdSense dashboard. One rail unit serves both side columns. */
  slots: { rail: string; banner: string };
}
export const ADS_META_NAME = 'bng-ads';
export const ADSENSE_CLIENT_PATTERN = /^ca-pub-\d{16}$/;
export const ADSENSE_SLOT_PATTERN = /^\d{1,20}$/;
```

- Produces (server): `ServerConfig.adsense: AdsenseConfig | null`, read from `ADSENSE_CLIENT`,
  `ADSENSE_SLOT_RAIL` and `ADSENSE_SLOT_BANNER` (trimmed; blank counts as unset, like the other
  vars).

- [ ] **Step 1: Write the failing tests** in `config.test.ts`:

```ts
const ADS = { ADSENSE_CLIENT: 'ca-pub-0000000000000000', ADSENSE_SLOT_RAIL: '111', ADSENSE_SLOT_BANNER: '222' };
test('ads are off when no publisher ID is set', () => {
  expect(loadConfig(DEV).adsense).toBeNull();
});
test('ads config comes from the three ADSENSE_ vars', () => {
  expect(loadConfig({ ...DEV, ...ADS, ADSENSE_CLIENT: ' ca-pub-0000000000000000 ' }).adsense).toEqual({
    client: 'ca-pub-0000000000000000', slots: { rail: '111', banner: '222' },
  });
});
test('a publisher ID without slot IDs refuses to start', () => {
  expect(() => loadConfig({ ...DEV, ADSENSE_CLIENT: ADS.ADSENSE_CLIENT })).toThrow(/ADSENSE_SLOT_RAIL/);
});
test('slot IDs without a publisher ID refuse to start', () => {
  expect(() => loadConfig({ ...DEV, ADSENSE_SLOT_RAIL: '1' })).toThrow(/ADSENSE_CLIENT/);
});
test('malformed IDs refuse to start', () => {
  expect(() => loadConfig({ ...DEV, ...ADS, ADSENSE_CLIENT: 'pub-123' })).toThrow(/ADSENSE_CLIENT/);
  expect(() => loadConfig({ ...DEV, ...ADS, ADSENSE_SLOT_BANNER: '12a' })).toThrow(/ADSENSE_SLOT_BANNER/);
});
```

- [ ] **Step 2: Run** `npx vitest run --project @bng/server test/config.test.ts`. Expected: the new
  tests FAIL.

- [ ] **Step 3: Implement.** Add the shared module. In `config.ts`, add the three vars to
  `envSchema`, add `superRefine` issues (the messages name the variable and say what is expected),
  and map to `adsense` in `transform`.

- [ ] **Step 4: Run the server tests and typecheck.** Expected: PASS (`createApp` does not read
  `adsense` until Task 4).

- [ ] **Step 5: Commit** `feat(ads): AdSense settings in server config`.

### Task 4: Server ad routes and the ads CSP

**Files:**
- Create: `packages/server/src/http/ads.ts`
- Modify: `packages/server/src/http/create-app.ts` (`Pick` gains `'adsense'`; mount the router
  before `precompressed`)
- Modify: `packages/server/test/precompressed.test.ts`, `client-ip.test.ts` (pass `adsense: null`)
- Test: `packages/server/test/ads.test.ts`

**Interfaces:**
- Consumes: `AdsenseConfig`, `ADS_META_NAME` (Task 3).
- Produces: `ADSENSE_LOADER_URL = 'https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js'`,
  `adsContentSecurityPolicy(nonce: string): string`,
  `renderAdsIndex(html: string, nonce: string, ads: AdsenseConfig): string`,
  `adsTxt(client: string): string`,
  `adsRouter(clientDist: string, ads: AdsenseConfig | null): express.Router`.
- The meta tag the client reads (Task 5):
  `<meta name="bng-ads" content="{&quot;client&quot;:…}">`, i.e. `JSON.stringify(ads)` with `&`,
  `"`, `<` and `>` escaped as HTML entities.

- [ ] **Step 1: Write the failing pure tests** in `ads.test.ts`:

```ts
const ADS = { client: 'ca-pub-0000000000000000', slots: { rail: '111', banner: '222' } };
const BUILT = '<!doctype html><html><head><link rel="modulepreload" crossorigin href="/assets/r.js">' +
  '<script type="module" crossorigin src="/assets/i.js"></script>' +
  '<script type="application/ld+json">{}</script></head><body></body></html>';
test('the ads CSP is Google\'s strict policy with this nonce', () => {
  const csp = adsContentSecurityPolicy('abc');
  expect(csp).toContain("script-src 'nonce-abc' 'unsafe-inline' 'unsafe-eval' 'strict-dynamic' https: http:");
  expect(csp).toContain("object-src 'none'");
  expect(csp).toContain("base-uri 'none'");
  expect(csp).toContain("frame-ancestors 'none'");
  expect(csp).not.toContain('default-src');
});
test('every script and module preload gets the nonce', () => {
  const html = renderAdsIndex(BUILT, 'abc', ADS);
  expect(html.match(/<script\b/g)).toHaveLength(3);
  expect(html.match(/<script nonce="abc"/g)).toHaveLength(3);
  expect(html).toMatch(/<link nonce="abc" rel="modulepreload"/);
});
test('the loader and the config meta go in the head', () => {
  const html = renderAdsIndex(BUILT, 'abc', ADS);
  expect(html).toContain(`<script nonce="abc" async src="${ADSENSE_LOADER_URL}?client=ca-pub-0000000000000000" crossorigin="anonymous"></script>`);
  const meta = /<meta name="bng-ads" content="([^"]*)">/.exec(html)?.[1];
  const decoded = meta?.replaceAll('&quot;', '"').replaceAll('&lt;', '<').replaceAll('&gt;', '>').replaceAll('&amp;', '&');
  expect(JSON.parse(decoded ?? '')).toEqual(ADS);
  expect(html.indexOf('bng-ads')).toBeLessThan(html.indexOf('</head>'));
});
test('ads.txt names the publisher as a direct Google seller', () => {
  expect(adsTxt('ca-pub-0000000000000000')).toBe('google.com, pub-0000000000000000, DIRECT, f08c47fec0942fa0\n');
});
```

  Then add HTTP tests in the same file, with a temp `dist` and `createApp` as in
  `precompressed.test.ts`:
  - With ads on, `GET /` returns 200. The CSP header contains `'nonce-` and the nonce in the body
    matches the header's. Two requests get different nonces. `Cache-Control` is `no-store`.
    `GET /index.html` behaves the same.
  - With ads on, `GET /acerca/` gets today's CSP (`default-src 'self'`, no nonce).
  - With ads off, `GET /` has today's CSP and no `bng-ads` meta, and `GET /ads.txt` returns 404.
  - With ads on, `GET /ads.txt` returns 200 `text/plain` with `adsTxt`'s line.
  - With ads on and no `index.html` in `dist`, `createApp` does not throw, and `GET /` returns
    today's 404 "Client build not found".

- [ ] **Step 2: Run** `npx vitest run --project @bng/server test/ads.test.ts`. Expected: FAIL, module
  not found.

- [ ] **Step 3: Implement `ads.ts`.** `adsContentSecurityPolicy` joins, in order:
  `script-src 'nonce-${nonce}' 'unsafe-inline' 'unsafe-eval' 'strict-dynamic' https: http:`,
  `object-src 'none'`, `base-uri 'none'`, `form-action 'self'`, `frame-ancestors 'none'`. That is
  Google's supported policy (support.google.com/adsense/answer/16283098) plus our two framing and
  form rules. Google warns that stricter policies break without notice, so say in a comment that
  default-src is left out on purpose and that report-only checking with a real ID is the follow-up.
  `adsRouter` reads `dist/index.html` once when the router is created (try/catch; if it is missing,
  the page routes fall through). It always handles `GET /ads.txt`. When ads are on, it also handles
  `GET /` and `/index.html`: a fresh nonce from `randomBytes(16).toString('base64')`, the
  `Content-Security-Policy` header overridden, `Cache-Control: no-store`, and a body from
  `renderAdsIndex`.

- [ ] **Step 4: Wire it into `createApp`** after the `/api` routes and before `precompressed`, and
  update the test callers.

- [ ] **Step 5: Run all server tests and the typecheck.** Expected: PASS.

- [ ] **Step 6: Commit** `feat(ads): serve the game page with AdSense and a nonce CSP when configured`.

### Task 5: Client ad slots and layout

**Files:**
- Create: `packages/client/src/ads/ad-config.ts`, `packages/client/src/ads/ad-slots.ts`,
  `packages/client/src/ads/mount-ads.ts`
- Modify: `packages/client/src/main.ts` (mount ads before `mountUi`)
- Modify: `packages/client/src/ui/styles.css` (`body.has-ads` layout)
- Test: `packages/client/test/ad-config.test.ts`, `packages/client/test/ad-slots.test.ts`

**Interfaces:**
- Consumes: `AdsenseConfig`, `ADS_META_NAME`, and both patterns from `@bng/shared`. The meta tag
  format comes from Task 4.
- Produces:
  - `parseAdConfig(content: string | null | undefined): AdsenseConfig | null`: `null` for a missing
    value, bad JSON, or a value of the wrong shape or format.
  - `type Orientation = 'landscape' | 'portrait'`
  - `type SlotId = 'left' | 'right' | 'bottom'`
  - `AD_SLOTS: readonly { id: SlotId; unit: 'rail' | 'banner'; orientation: Orientation }[]`:
    left and right are rails shown in landscape; bottom is the banner shown in portrait.
  - `slotsToPush(orientation: Orientation, pushed: ReadonlySet<SlotId>): SlotId[]`
  - `mountAds(mode: { kind: 'live'; config: AdsenseConfig } | { kind: 'preview' }): void`

- [ ] **Step 1: Write the failing tests.**

```ts
// ad-config.test.ts
const ADS = { client: 'ca-pub-0000000000000000', slots: { rail: '111', banner: '222' } };
test('reads the config the server writes', () => expect(parseAdConfig(JSON.stringify(ADS))).toEqual(ADS));
test('no meta means no ads', () => { expect(parseAdConfig(null)).toBeNull(); expect(parseAdConfig(undefined)).toBeNull(); });
test('broken or wrong-shaped config means no ads', () => {
  expect(parseAdConfig('{')).toBeNull();
  expect(parseAdConfig(JSON.stringify({ ...ADS, client: 'pub-1' }))).toBeNull();
  expect(parseAdConfig(JSON.stringify({ client: ADS.client }))).toBeNull();
});
// ad-slots.test.ts
test('landscape pushes both rails, portrait the banner', () => {
  expect(slotsToPush('landscape', new Set())).toEqual(['left', 'right']);
  expect(slotsToPush('portrait', new Set())).toEqual(['bottom']);
});
test('a slot is pushed once, even after rotating back', () => {
  expect(slotsToPush('landscape', new Set(['left', 'right', 'bottom']))).toEqual([]);
  expect(slotsToPush('portrait', new Set(['left', 'right']))).toEqual(['bottom']);
});
```

- [ ] **Step 2: Run** `npx vitest run --project @bng/client test/ad-config.test.ts test/ad-slots.test.ts`.
  Expected: FAIL.

- [ ] **Step 3: Implement `ad-config.ts` and `ad-slots.ts`.**

- [ ] **Step 4: Run the tests again.** Expected: PASS.

- [ ] **Step 5: Implement `mountAds`.**
  - Add the class `has-ads` to `body`.
  - Create `<aside class="ad ad--rail ad--left" aria-label="Publicidad">` and the matching right
    rail as body children before and after `#stage`, and `<aside class="ad ad--banner">` after it.
  - Live mode: each aside holds `<ins class="adsbygoogle" data-ad-client=… data-ad-slot=…>`, using
    the rail or banner unit, with no `data-ad-format` because CSS fixes the size.
  - Preview mode: each aside holds a placeholder box labelled `Anuncio 160×600` (or the size in
    effect) instead.
  - Track orientation with `matchMedia('(orientation: landscape)')`. In live mode, push
    `(window.adsbygoogle ||= []).push({})` for each id from `slotsToPush` now and on every change
    event, and record what was pushed.
  - Declare `adsbygoogle` on `Window` in this file.

  In `main.ts`, before `mountUi`:
  - Read `document.querySelector(`meta[name="${ADS_META_NAME}"]`)?.getAttribute('content')`.
  - Call `mountAds({ kind: 'live', config })` when it parses.
  - Otherwise call `mountAds({ kind: 'preview' })` when `import.meta.env.DEV && import.meta.env.VITE_ADS_PREVIEW === '1'`.

- [ ] **Step 6: Lay out `body.has-ads` in `styles.css`.** Rules without the class stay untouched.
  - **Landscape:** a 3-column grid (rail, stage, rail). Rails are 160px wide with an 8px gap.
    `#stage` width is `min(100vw - 2 × (160px + 16px), 100dvh × 4/3)`, keeping the existing
    `100vh` fallback line. The rail `ins` or placeholder is 160×600, centred vertically.
  - **Landscape with `max-height: 639px`:** rails and their units shrink to 120px wide and 120×240.
  - **Portrait:** stage and then banner, stacked and centred. `#stage` width is
    `min(100vw, (100dvh - 100px - 16px) × 4/3)`. The banner unit is 320×100.
  - Each orientation hides the other's asides with `display: none`.
  - The placeholder is a dashed grey border with its label centred in Tiny5.

- [ ] **Step 7: Verify in a browser.** Run `$env:VITE_ADS_PREVIEW='1'; npm run dev` and check the
  Playwright browser at 1920×1080, 1366×768, 1280×800, 1280×720, 844×390 and 390×844.
  - Expected: placeholders appear only where the layout puts them, the stage keeps 4:3, and the
    stage never overlaps an ad or the window edge.
  - Expected: at 1920×1080 the stage is the same size as without ads (1440×1080).
  - Expected: the menu, a match and the editor still fit and take clicks.

  Then, without the variable, check that the layout matches today's.

  Then test with a fake ID. Put these in a root `.env.local`: `NODE_ENV=development`,
  `ADSENSE_CLIENT=ca-pub-0000000000000000`, `ADSENSE_SLOT_RAIL=1`, `ADSENSE_SLOT_BANNER=2`. Run
  `npm run build && npm start` and open `/`.
  - Expected: the `adsbygoogle.js` request happens and the `ins` elements exist.
  - Expected: no CSP errors block our own scripts (Phaser boots, the socket connects). Google's own
    errors about the fake ID are fine.

  Finally, `npm test`, `npm run lint` and `npm run typecheck` pass.

- [ ] **Step 8: Commit** `feat(ads): side rails and portrait banner around the game`.

### Task 6: Docs and README refresh

**Files:**
- Create: `docs/ads.md`
- Modify: `README.md`, `docs/deployment.md`

- [ ] **Step 1: Write `docs/ads.md`** for the user, who is learning how ads work. Cover:
  - **How it fits together:** the loader tag, `ins` units, `push`, the meta handoff, nonce CSP and
    `ads.txt`, each pointing to its file.
  - **Previewing locally:** `VITE_ADS_PREVIEW=1` with `npm run dev`.
  - **Running with a real or fake ID:** the root `.env.local` from Task 5 Step 7.
  - **AdSense dashboard steps:** create an account, add the site, create the rail (responsive unit,
    sized by CSS) and banner units, and turn on the Privacy & messaging consent message for
    EEA/UK/Switzerland.
  - **Why the Railway URL can't be approved:** a domain you own is needed, plus `ads.txt` at its
    root.
  - **The CSP follow-up:** with a real ID, switch the header to `Content-Security-Policy-Report-Only`,
    browse, read the console, then enforce.
  - **Turning ads on in production:** set the three vars in Railway. Today they are deliberately
    unset.
  - **Search Console:** add a URL-prefix property and put the token in
    `VITE_GOOGLE_SITE_VERIFICATION`.

- [ ] **Step 2: Refresh `README.md`.**
  - Fix the game description: rooms, a level playlist instead of "three levels", accounts, the
    level editor and levels stored in the database.
  - Add the live URL.
  - Server architecture: add `/api/auth` and `/api/levels`, the about and privacy pages, `robots.txt`,
    `sitemap.xml` and `ads.txt`.
  - Env list: add `ADSENSE_CLIENT`, `ADSENSE_SLOT_RAIL` and `ADSENSE_SLOT_BANNER`, and point to
    `packages/client/.env` for the site settings.
  - Authors: Jesús Imitola as author and maintainer; the original university version by Jesús
    Imitola, Santiago Guerrero and Julio Mendoza.

  Check every other claim against the code as you edit.

- [ ] **Step 3: In `docs/deployment.md`,** add a line under the env var table: the ADSENSE vars
  are deliberately unset in production; see `docs/ads.md`. Note that a domain change also means
  updating `VITE_SITE_URL` in `packages/client/.env` before redeploying.

- [ ] **Step 4: Verify** that every path and command named in the docs exists, and that
  `npx prettier --check README.md docs` passes.

- [ ] **Step 5: Commit** `docs: how the ads work, README refresh`.
