# obulou-pwa-compatibility.md

**Status:** Source of truth, version 1
**Based on:** `obulou-app-portal-active-chevy2-patch-12` (files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, service worker cache `obulou-portal-v14`)
**Audience:** People and AI assistants who build or vibe-code Progressive Web Apps (PWAs) for Obulou.

This file says what a PWA needs to work well on Android, Windows, macOS, and iPhone or iPad. It also lists the gaps in the example repo, so you do not copy them by mistake.

---

## 1. Rules at a glance

### MUST

- Serve the app over **HTTPS**. (`localhost` is fine for testing.)
- Link the manifest in `<head>`: `<link rel="manifest" href="/manifest.webmanifest">`.
- The manifest must have `name` (or `short_name`), `start_url`, `display` set to `"standalone"`, and `icons`.
- Ship **PNG icons** at **192×192** and **512×512** in the manifest. Do not rely on SVG alone.
- Register a **service worker** at the site root (`/sw.js`), so its scope covers the whole app.
- The service worker must have a `fetch` handler.
- When any cached file changes, **bump the cache name**, and delete old caches in `activate`.
- Escape all text that goes into HTML. Check every URL before you put it in an `href`.

### SHOULD

- Add an `apple-touch-icon` that is a **PNG, 180×180**.
- Provide a separate **maskable** icon with a safe zone (see section 5).
- Set `theme_color` and `background_color` in the manifest.
- Put the theme script in `<head>` before the CSS, so the page does not flash the wrong colour.
- Wrap `localStorage` calls in `try/catch`. Some browsers block storage in private mode.
- Decide what happens offline, for the shell and for the data. Write it down.

### AVOID

- SVG-only icons in the manifest.
- Putting `any` and `maskable` on the same icon file.
- Using `innerHTML` with data from a CMS or API that you do not fully control.
- Caching API responses without a clear plan for stale data.
- Assuming the install button (`beforeinstallprompt`) works on iPhone. It does not.
- Changing app name or colours in one place only (for example, only in JavaScript).

---

## 2. File map (example repo)

| File | Role | Notes |
|---|---|---|
| `index.html` | The whole app: HTML, CSS, JavaScript | Theme script in head, data loading, runtime icon update, service worker registration |
| `manifest.webmanifest` | Install settings (name, colours, icons, start URL) | Static file. Good. Uses `"id": "/"`, which is correct and should stay. |
| `sw.js` | Offline support and caching | Versioned cache. Navigation requests fall back to `/index.html`. |
| `icon.svg` | One vector icon, used everywhere | Works for the favicon. Not enough alone for install and iOS (see section 5). |

Keep these four files at the **root** of the site. Paths like `/sw.js` and `/manifest.webmanifest` are absolute.

---

## 3. Recommended `<head>` template

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <!-- Colour of the browser UI. Keep it in sync with the manifest and the theme. -->
  <meta name="theme-color" content="#f9f9ff" id="meta-theme-color" />

  <!-- iOS home-screen behaviour -->
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="Obulou" />

  <title>Obulou</title>

  <!-- Icons -->
  <link rel="icon" href="/icons/favicon.svg" type="image/svg+xml" />
  <link rel="icon" href="/icons/icon-192.png" type="image/png" sizes="192x192" />
  <link rel="apple-touch-icon" href="/icons/apple-touch-icon.png" sizes="180x180" />

  <!-- Manifest -->
  <link rel="manifest" href="/manifest.webmanifest" />

  <!-- Theme script: runs before CSS to avoid a flash of the wrong theme -->
  <script>
    (function () {
      let saved = 'auto';
      try { saved = localStorage.getItem('obulou_theme') || 'auto'; } catch (e) {}
      const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
      const resolved = saved === 'auto' ? (prefersDark ? 'dark' : 'light') : saved;
      document.documentElement.setAttribute('data-theme', resolved);
      document.documentElement.setAttribute('data-theme-mode', saved);
    })();
  </script>

  <style>/* design tokens and layout go here */</style>
</head>
```

---

## 4. Manifest rules

### Recommended `manifest.webmanifest`

```json
{
  "id": "/",
  "name": "Obulou",
  "short_name": "Obulou",
  "description": "Obulou App Portal",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "background_color": "#111318",
  "theme_color": "#004c97",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any" },
    { "src": "/icons/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

### Field notes

- **`id`**: A stable identity for the app. Once set, do not change it, or the install may be seen as a new app.
- **`name` and `short_name`**: Keep `short_name` short (about 12 characters or less), because the home screen cuts long names.
- **`start_url` and `scope`**: Use `/` for a whole-site app. If the app lives in a sub-path, both must start with that path.
- **`display`**: `standalone` hides the browser bar. Use `minimal-ui` only if you need a small back button.
- **`background_color`**: Shown on the splash screen. Use the dark background if your app is dark by default.
- **`theme_color`**: Colour of the title bar in installed apps. Should match `<meta name="theme-color">` for the matching theme.
- **`purpose`**: Use `any` and `maskable` in **separate** icon entries, never together on one file.

### Name and colours are static

The manifest is a **static file** in the current repo. The app name and icon are fixed at install time. If the CMS changes the title later, the open browser tab will update, but an installed app keeps its old name. Tell users to reinstall if the name changes a lot.

---

## 5. Icons

### Required set

| File | Size | Type | Used by |
|---|---|---|---|
| `favicon.svg` (optional) | any | SVG | Browser tabs |
| `icon-192.png` | 192×192 | PNG | Android, install |
| `icon-512.png` | 512×512 | PNG | Android, splash, install |
| `icon-maskable-512.png` | 512×512 | PNG | Android adaptive icons |
| `apple-touch-icon.png` | 180×180 | PNG | iPhone and iPad home screen |

### Safe zone for maskable icons

Android crops maskable icons into circles, squircles, and other shapes. Keep the logo inside the **central 80%** of the image (a circle about 410 px wide on a 512 px icon). Let the background fill the whole square.

### Example repo: what is missing

- `icon.svg` is used for every icon entry, with `"sizes": "512x512 any"`. The file is not really 512 px, and the `sizes` value is wrong for an SVG.
- The **same** file is used as `any` and `maskable`. Maskable icons need extra padding, so the logo can get cut off.
- `apple-touch-icon` points to `/icon.svg`. iPhone and iPad expect a **PNG**. Treat the iPhone home-screen icon as unreliable until a PNG is added.
- An earlier patch in this repo generated PNG icons (192 and 512) at runtime for the manifest. The current patch removed that. If you want the best install support, bring back PNG icons, either as static files (recommended) or generated at runtime.

---

## 6. Service worker rules

### Caching strategy used in the example

| Request | Strategy | Why |
|---|---|---|
| Page navigation (`mode === 'navigate'`) | Network first, then `/index.html` from cache | Shows the latest page when online, and the shell when offline |
| Other same-origin GET requests | Network first, then cache | Works offline for static files |
| Cross-origin requests (API, fonts) | Network only, not cached | Data is never stale in the cache, but it is not available offline |

### Recommended `sw.js`

```js
const CACHE_NAME = 'app-v1'; // bump this when any cached file changes
const CORE_ASSETS = [
  '/',
  '/index.html',
  '/manifest.webmanifest',
  '/icon.svg'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(CORE_ASSETS))
  );
  // Optional. Takes over at once. See the note below.
  self.skipWaiting();
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(keys.filter((k) => k !== CACHE_NAME).map((k) => caches.delete(k)))
    )
  );
  self.clients.claim();
});

self.addEventListener('fetch', (event) => {
  const req = event.request;
  if (req.method !== 'GET') return;

  // Page navigations: network first, fall back to the cached shell
  if (req.mode === 'navigate') {
    event.respondWith(
      fetch(req)
        .then((res) => {
          if (res.ok) caches.open(CACHE_NAME).then((c) => c.put(req, res.clone()));
          return res;
        })
        .catch(() => caches.match('/index.html'))
    );
    return;
  }

  // Same-origin assets: network first, fall back to cache
  if (new URL(req.url).origin === self.location.origin) {
    event.respondWith(
      fetch(req)
        .then((res) => {
          if (res.ok) caches.open(CACHE_NAME).then((c) => c.put(req, res.clone()));
          return res;
        })
        .catch(() => caches.match(req))
    );
  }
  // Cross-origin: let the browser handle it
});
```

### Notes on the service worker

- **Cache name is the update switch.** If you change a file and do not bump `CACHE_NAME`, users may keep the old version. The example went from `v13` to `v14` for this reason.
- **`skipWaiting()` and `clients.claim()`** make the new version take over at once. This is fine for small apps. For bigger apps, let the user choose when to refresh, because a page can mix old and new code.
- **`cache.addAll()` is all or nothing.** If one file in `CORE_ASSETS` fails, the install fails. Keep the list short and correct.
- **Only cache responses with `res.ok`.** Do not store error pages.
- **Service workers need a secure context.** That means HTTPS or `localhost`.
- **Do not cache API responses without a plan.** If you want offline data, use "stale while revalidate": show the cached data first, then update it from the network.

---

## 7. Dynamic branding (CMS-driven title, icon, description)

The example pulls the title, description, and SVG icon from PocketBase.

### What works

- `document.title` and the header text update at runtime. Good.
- Changing `<link rel="icon">` to a data URI SVG updates the browser tab icon. Good.
- Rendering an SVG to a PNG with a `<canvas>` (`svgToPngDataUrl`) works, **if the SVG is self-contained**. No external images, no web fonts inside the SVG. External resources can "taint" the canvas, and then `toDataURL()` throws an error.
- Updating `<meta name="theme-color">` when the user changes the theme. Good.

### What does not update

- The **manifest** does not change at runtime in the current version. Installed apps keep the name and icon from install time.
- iPhone reads the `apple-touch-icon` tag when the user adds the app to the home screen. A runtime change may or may not be picked up, so do not depend on it.

### Rule

If branding must be right for installed apps, generate the manifest and the PNG icons **at build time** or store them as static files. Do not rely on runtime changes for install-time data.

---

## 8. Security rules

- **`escapeHtml()`** for every piece of text you insert with a template string. The example does this well.
- **`sanitizeUrl()`** for every link. The example only allows `http://`, `https://`, and `/`. Keep that rule. It blocks `javascript:` links.
- **`innerHTML` with `SVG_Icon`** is a risk. Anyone who can edit the CMS can put script-like content into the page. Either:
  - Trust the CMS only if it is locked down to admins, and say so in the docs, or
  - Sanitise the SVG first. Remove `<script>`, `on*` attributes, `<foreignObject>`, and external `href`s.
- **Keep secrets out of the front end.** Anything in the JavaScript is public.
- **Set a Content Security Policy (CSP)** when you can. The example depends on Google Fonts and a PocketBase API on another origin, so the CSP must allow those.

---

## 9. Theme and colour

- Use **CSS variables** (design tokens) for all colours. The example uses Material Design 3 tokens with `[data-theme="dark"]` overrides.
- Put the theme script in `<head>` before the stylesheet, so there is no flash.
- Keep three colour values in sync:
  1. `<meta name="theme-color">` (browser UI, updated by JavaScript)
  2. `theme_color` in the manifest (installed app title bar)
  3. `background_color` in the manifest (splash screen)
- **Known mismatch in the example:** the page meta is `#f9f9ff` (light) while the manifest `theme_color` is `#004c97`. This is not wrong, but decide what the installed app should look like and set both to match.
- Wrap `localStorage` in `try/catch`. The example does not, so a blocked storage will stop the script.

---

## 10. Offline behaviour

The example does two things well:

- The **shell** (HTML, icon, manifest) loads offline, because it is cached.
- If the data request fails, the page shows a clear message and a **Retry** button.

Known limit: the **data** does not load offline, because the API is on another origin and is not cached.

Pick one of these for each app and write it down:

1. **Shell only** (the example): the app opens, but shows "unable to load" offline.
2. **Shell plus last-known data**: cache the JSON with "stale while revalidate", and show a small "offline, showing saved data" note.
3. **Full offline**: store data locally (for example, IndexedDB), and sync later.

---

## 11. Accessibility and motion

Good patterns in the example, keep them:

- Buttons have `aria-label` where there is no visible text.
- Modal dialogs use `role="dialog"`, `aria-modal="true"`, and move focus to the close button.
- **Escape** closes the modal and the menu.
- Right-click on a launcher tile opens the details panel. It must be reachable by keyboard too. The example has an info button for this, which covers keyboard users.
- A `prefers-reduced-motion` media query turns off animations.

---

## 12. Testing checklist

Run these before each release.

1. **Chrome DevTools → Application → Manifest.** No errors or warnings. Icons show as expected.
2. **Chrome DevTools → Application → Service Workers.** The worker is active and `sw.js` is the right version.
3. **Android Chrome.** Use the browser menu → "Install app". Check the icon, name, and splash.
4. **iPhone Safari.** Share → "Add to Home Screen". Check the icon and name. Open it and check it runs in standalone mode.
5. **Offline.** DevTools → Network → Offline. Reload. The shell should show. Check the data message.
6. **Update.** Change one file, bump `CACHE_NAME`, deploy. Reload twice in a normal tab. The new version should appear.
7. **Themes.** Test light, dark, and auto, on both the page and the installed app.
8. **Small phones.** Test at 360 px width. Check the grid and the header.
9. **Lighthouse** (Chrome). Run the installability and performance checks, if your version of Lighthouse still includes them.

---

## 13. Checklist for AI assistants (vibe-coding)

When you ask an AI to build a PWA, paste this block into your prompt:

```
Build a PWA that follows obulou-pwa-compatibility.md.
- Serve at the site root. Files: index.html, manifest.webmanifest, sw.js.
- Manifest: name, short_name, start_url "/", scope "/", display "standalone",
  background_color, theme_color, and PNG icons: 192, 512, and a separate
  maskable 512 with an 80% safe zone. Also provide apple-touch-icon.png (180x180).
- Service worker: versioned CACHE_NAME, cleanup in activate, network-first for
  navigation with cached /index.html fallback, and a fetch handler.
- Escape all text inserted into HTML. Allow only http, https, or "/" in links.
- Wrap localStorage in try/catch. Put the theme script before the CSS.
- State what works offline and what does not.
- Do not use innerHTML with untrusted data.
- Tell me how to test install on Android and iPhone.
```

---

## 14. Known gaps in the example repo (do not copy these)

| # | Gap | Fix |
|---|---|---|
| 1 | Only SVG icon in the manifest, with a wrong `sizes` value | Add PNG 192 and 512 |
| 2 | Same icon used for `any` and `maskable` | Separate maskable icon with 80% safe zone |
| 3 | `apple-touch-icon` is an SVG | Use a 180×180 PNG |
| 4 | Manifest is static, so CMS name and icon changes do not reach installed apps | Document this, or generate the manifest at build time |
| 5 | `localStorage` is not wrapped in `try/catch` | Wrap it |
| 6 | Meta `theme-color` and manifest `theme_color` do not match | Choose one value per theme and use it in both |
| 7 | `SVG_Icon` from the CMS is inserted with `innerHTML` | Sanitise, or limit editing to admins |
| 8 | API data is not cached, so the app shows an error offline | Decide: shell only, or add stale-while-revalidate |
| 9 | `skipWaiting()` and `clients.claim()` switch versions at once | Fine for small apps. Consider a "new version, refresh?" prompt for larger ones. |
| 10 | Google Fonts are not cached by the service worker | Acceptable. Add system font fallbacks, which the example already has. |

What the example does **well** and you should keep:

- `id: "/"` in the manifest.
- Standalone display, with dark background colour.
- Cache versioning with cleanup.
- Navigation fallback to the cached shell.
- `escapeHtml`, `sanitizeUrl`, and a safe URL check.
- Theme script before CSS, and `prefers-reduced-motion`.
- Modal focus handling and Escape to close.
- A clear error state with Retry.

---

## 15. Change log

- **v1:** First version. Based on `obulou-app-portal-active-chevy2-patch-12`. Includes rules, templates, testing checklist, and the known-gaps list.
