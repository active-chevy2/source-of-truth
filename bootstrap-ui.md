# Obulou Bootstrap UI — Design System & Source of Truth

This document is the canonical UI specification extracted from `kalvin.one` for **Obulou** IT hobby projects. Use this file as context when instructing an AI to generate new static websites or refactor existing interfaces to match this exact Bootstrap 5 UI.

---

## 1. Core Philosophy & Stack

* **Zero-Custom-Theme Bootstrap:** Relies strictly on stock **Bootstrap 5.3.3** and **Bootstrap Icons 1.13.1** via CDN. Avoid custom CSS overrides, custom color palettes, or build steps; use native Bootstrap utility classes (`bg-body-tertiary`, `text-body-secondary`, `border-bottom`, etc.) so components adapt automatically to light and dark modes.
* **Zero-Flicker Dark Mode:** Uses Bootstrap's native `data-bs-theme="light|dark"` attribute on `<html>`, resolved via an inline `<script>` in `<head>` *before* stylesheets paint.
* **Single-File / Static Friendly:** Designed for vanilla HTML5 + JS (`index.html`, `blog.html`, etc.) with progressive enhancement (static fallback HTML hydrated by API/JSON data).

---

## 2. Dependencies & Head Boilerplate

Every HTML page **must** include the following `<head>` setup, including the inline theme script and minimal helper CSS:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#f8f9fa" id="meta-theme-color" />
  <title>Page Title — Obulou</title>

  <!-- Bootstrap 5.3.3 & Bootstrap Icons 1.13.1 -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.13.1/font/bootstrap-icons.min.css" rel="stylesheet" />

  <!-- Zero-flicker theme initialization (MUST run before body renders) -->
  <script>
    (function () {
      var saved = 'auto';
      try { saved = localStorage.getItem('obulou_theme') || 'auto'; } catch (e) {}
      var dark = window.matchMedia('(prefers-color-scheme: dark)').matches;
      document.documentElement.setAttribute('data-bs-theme', saved === 'auto' ? (dark ? 'dark' : 'light') : saved);
    })();
  </script>

  <!-- Only permitted custom utility classes -->
  <style>
    .site-icon svg { width: 100%; height: 100%; display: block; }
    .line-clamp-2 { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
  </style>
</head>
```

And right before `</body>`:
```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

---

## 3. Page Shell & Layout Grid

Every page follows a strict three-part vertical structure: **Sticky Navbar** $\rightarrow$ **Main Container** $\rightarrow$ **Minimal Footer**.

### A. Sticky Top Navbar
* Classes: `navbar navbar-expand-md bg-body-tertiary border-bottom sticky-top`
* Brand: `navbar-brand d-flex align-items-center gap-2 fw-bold` with a `1.75rem × 1.75rem` inline SVG icon (`<span class="site-icon d-inline-block" style="width: 1.75rem; height: 1.75rem" data-site-icon aria-hidden="true">`).
* Navigation: `navbar-nav me-auto` on the left; Theme Switcher Dropdown (`navbar-nav` $\rightarrow$ `nav-item dropdown`) on the right.

```html
<nav class="navbar navbar-expand-md bg-body-tertiary border-bottom sticky-top">
  <div class="container">
    <a class="navbar-brand d-flex align-items-center gap-2 fw-bold" href="/">
      <span class="site-icon d-inline-block" style="width: 1.75rem; height: 1.75rem" data-site-icon aria-hidden="true">
        <!-- SVG Logo Here -->
      </span>
      <span>Project Name</span>
    </a>

    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#mainNav" aria-controls="mainNav" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>

    <div class="collapse navbar-collapse" id="mainNav">
      <ul class="navbar-nav me-auto">
        <li class="nav-item"><a class="nav-link active" aria-current="page" href="/">Home</a></li>
        <li class="nav-item"><a class="nav-link" href="/blog.html">Blog</a></li>
      </ul>
      <ul class="navbar-nav">
        <li class="nav-item dropdown">
          <button class="nav-link dropdown-toggle d-flex align-items-center gap-2 bg-transparent border-0" id="theme-toggle" type="button" data-bs-toggle="dropdown" aria-expanded="false" aria-label="Toggle theme">
            <i class="bi bi-circle-half" id="theme-icon" aria-hidden="true"></i>
            <span class="d-md-none">Theme</span>
          </button>
          <ul class="dropdown-menu dropdown-menu-end" aria-labelledby="theme-toggle">
            <li><button type="button" class="dropdown-item d-flex align-items-center gap-2" data-set-theme="auto"><i class="bi bi-circle-half" aria-hidden="true"></i>Auto<i class="bi bi-check2 ms-auto d-none" aria-hidden="true"></i></button></li>
            <li><button type="button" class="dropdown-item d-flex align-items-center gap-2" data-set-theme="light"><i class="bi bi-sun-fill" aria-hidden="true"></i>Light<i class="bi bi-check2 ms-auto d-none" aria-hidden="true"></i></button></li>
            <li><button type="button" class="dropdown-item d-flex align-items-center gap-2" data-set-theme="dark"><i class="bi bi-moon-stars-fill" aria-hidden="true"></i>Dark<i class="bi bi-check2 ms-auto d-none" aria-hidden="true"></i></button></li>
          </ul>
        </li>
      </ul>
    </div>
  </div>
</nav>
```

### B. Main Wrapper & Footer
* Main wrapper: `<div class="container py-4 py-md-5">`
* Section spacing: `mb-5` between major vertical blocks.
* Footer: `border-top py-3 d-flex align-items-center justify-content-between small text-body-secondary` (includes a `1.1rem × 1.1rem` `.site-icon` on the left and a secondary navigation link on the right).

```html
<footer class="border-top py-3 d-flex align-items-center justify-content-between small text-body-secondary">
  <span class="d-inline-flex align-items-center gap-2">
    <span class="site-icon d-inline-block" style="width: 1.1rem; height: 1.1rem" data-site-icon aria-hidden="true"></span>
    <span>obulou.org</span>
  </span>
  <a href="/blog.html">Blog</a>
</footer>
```

---

## 4. Component Patterns

### 1. Profile / Project Hero Header
Used at the top of landing/dashboard pages. Horizontal flex/row alignment on all viewports with a circular `6.5rem` avatar.

```html
<header class="row align-items-center g-3 mb-5">
  <div class="col-auto">
    <img
      class="rounded-circle img-thumbnail object-fit-cover"
      style="width: 6.5rem; height: 6.5rem"
      src="..."
      alt="Avatar"
      loading="eager"
    />
  </div>
  <div class="col">
    <h1 class="display-6 fw-bold mb-1">Title / Display Name</h1>
    <p class="lead fs-6 text-body-secondary mb-2">Concise bio or project summary.</p>
    <div class="d-flex flex-wrap gap-2" aria-label="Metadata">
      <span class="badge text-bg-secondary fw-normal"><strong>Key</strong> · Value</span>
    </div>
  </div>
</header>
```

### 2. Categorised Launcher / Tool Cards Grid
Used for links, apps, services, or bookmarks grouped under `h2` section headers.
* **Section Heading:** `<h2 class="h5 border-bottom pb-2 mb-3">Category Name</h2>`
* **Responsive Grid:** `row row-cols-2 row-cols-md-3 row-cols-lg-4 g-3`
* **Card Structure:** Equal height (`card h-100`), icon + title in `card-body`, action buttons in a borderless `card-footer`.

```html
<section class="mb-5">
  <h2 class="h5 border-bottom pb-2 mb-3">Category</h2>
  <div class="row row-cols-2 row-cols-md-3 row-cols-lg-4 g-3">
    <div class="col">
      <div class="card h-100">
        <div class="card-body d-flex align-items-center gap-3">
          <i class="bi bi-github fs-2 text-primary lh-1" aria-hidden="true"></i>
          <h3 class="h6 card-title mb-0 text-break">Item Title</h3>
        </div>
        <div class="card-footer bg-transparent border-top-0 pt-0 d-flex gap-2">
          <a class="btn btn-primary btn-sm flex-grow-1" href="https://example.com" rel="me">Open</a>
          <button type="button" class="btn btn-outline-secondary btn-sm" aria-label="Details" title="Details">
            <i class="bi bi-info-circle" aria-hidden="true"></i>
          </button>
        </div>
      </div>
    </div>
  </div>
</section>
```

### 3. Feed / Updates List Card
Used on homepages to preview recent posts, changelogs, or activity items inside a unified card container.

```html
<section class="mb-5">
  <div class="card">
    <div class="card-header d-flex justify-content-between align-items-center">
      <h2 class="h6 mb-0">Recent Updates</h2>
      <a href="/blog.html" class="small">All posts</a>
    </div>
    <div class="list-group list-group-flush">
      <a class="list-group-item list-group-item-action d-flex flex-column flex-sm-row justify-content-between gap-2" href="#post-id">
        <div>
          <h3 class="h6 mb-1">Post Title</h3>
          <time class="d-block small text-body-secondary mb-1">28 Nov 2026</time>
          <p class="small text-body-secondary mb-0 line-clamp-2">Truncated two-line preview text...</p>
        </div>
        <span class="btn btn-outline-primary btn-sm align-self-sm-start text-nowrap">
          Read <i class="bi bi-arrow-right" aria-hidden="true"></i>
        </span>
      </a>
    </div>
  </div>
</section>
```

### 4. Article / Media Card Grid (Blog Index)
* **Grid:** `row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4`
* **Card:** `card h-100 shadow-sm` with a `16x9` cover image container and `stretched-link` on the heading so the entire card is clickable.

```html
<div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
  <div class="col">
    <div class="card h-100 shadow-sm">
      <div class="ratio ratio-16x9 bg-body-tertiary">
        <img class="card-img-top object-fit-cover" src="..." alt="" loading="lazy" />
      </div>
      <div class="card-body">
        <h2 class="h5 card-title">
          <a class="stretched-link link-body-emphasis text-decoration-none" href="#id">Card Title</a>
        </h2>
        <p class="card-text text-body-secondary small mb-0">Excerpt text...</p>
      </div>
      <div class="card-footer small text-body-secondary">28 November 2026</div>
    </div>
  </div>
</div>
```

### 5. Single Reader / Article View
Centered narrow column (`col-lg-9 col-xl-8 mx-auto`) preceded by a compact back button (`btn btn-outline-secondary btn-sm mb-4`).
* **Markdown/Rich Text Element Mapping:**
  * Headings: `h3` (`class="h5 mt-4 mb-3"`) and `h4` (`class="h6 mt-4 mb-3"`)
  * Paragraphs: `p` (`class="mb-3"`)
  * Code blocks: `pre` (`class="bg-body-tertiary border rounded p-3 mb-3"`) wrapping `<code>`
  * Blockquotes: `blockquote` (`class="blockquote border-start border-3 ps-3 text-body-secondary fs-6"`)
* **Action Footer inside `card-body`:** `d-flex align-items-center justify-content-end gap-3 pt-3 border-top` with `btn btn-primary btn-sm`.

### 6. Details Modal (`modal-dialog-centered`)
Used for inspecting metadata, descriptions, or secondary actions without leaving the page.

```html
<div class="modal fade" id="detailModal" tabindex="-1" aria-hidden="true">
  <div class="modal-dialog modal-dialog-centered">
    <div class="modal-content">
      <div class="modal-header">
        <div class="d-flex align-items-center gap-3 overflow-hidden">
          <span class="text-primary fs-1 lh-1"><i class="bi bi-info-circle"></i></span>
          <div class="overflow-hidden">
            <h2 class="modal-title h5 mb-0">Modal Title</h2>
            <div class="text-body-secondary small text-truncate">subtitle.example.com</div>
          </div>
        </div>
        <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
      </div>
      <div class="modal-body">
        <p class="text-body-secondary mb-0">Detailed description text.</p>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-outline-secondary" data-bs-dismiss="modal">Close</button>
        <a class="btn btn-primary" href="#">Primary Action <i class="bi bi-box-arrow-up-right ms-1"></i></a>
      </div>
    </div>
  </div>
</div>
```

### 7. Status / Empty / Error Alerts
Centered muted alert banner for loading states, empty collections, or network errors:
```html
<div class="alert alert-secondary text-center" role="status">Loading…</div>
```

---

## 5. Theme Switcher JavaScript Controller

Include this standard script on every page to wire up the Auto/Light/Dark dropdown, sync `<meta name="theme-color">`, and listen to OS theme changes:

```javascript
const mediaQuery = window.matchMedia('(prefers-color-scheme: dark)');
const metaThemeColor = document.getElementById('meta-theme-color');
const THEME_ICONS = { auto: 'bi-circle-half', light: 'bi-sun-fill', dark: 'bi-moon-stars-fill' };
const THEME_STORAGE_KEY = 'obulou_theme';

function savedTheme() {
  try { return localStorage.getItem(THEME_STORAGE_KEY) || 'auto'; } catch { return 'auto'; }
}

function applyTheme(mode) {
  try { localStorage.setItem(THEME_STORAGE_KEY, mode); } catch (e) {}
  const resolved = mode === 'auto' ? (mediaQuery.matches ? 'dark' : 'light') : mode;
  document.documentElement.setAttribute('data-bs-theme', resolved);
  if (metaThemeColor) {
    metaThemeColor.setAttribute('content', resolved === 'dark' ? '#212529' : '#f8f9fa');
  }

  const iconEl = document.getElementById('theme-icon');
  if (iconEl) iconEl.className = `bi ${THEME_ICONS[mode]}`;

  document.querySelectorAll('[data-set-theme]').forEach((btn) => {
    const isActive = btn.dataset.setTheme === mode;
    btn.classList.toggle('active', isActive);
    btn.setAttribute('aria-pressed', String(isActive));
    const check = btn.querySelector('.bi-check2');
    if (check) check.classList.toggle('d-none', !isActive);
  });
}

document.querySelectorAll('[data-set-theme]').forEach((btn) => {
  btn.addEventListener('click', () => applyTheme(btn.dataset.setTheme));
});
mediaQuery.addEventListener('change', () => {
  if (savedTheme() === 'auto') applyTheme('auto');
});
applyTheme(savedTheme());
```

---

## 6. AI Prompting Instructions (How to Use This File)

When asking an AI to build a new Obulou tool or migrate an existing UI, attach this file and use one of the following directives:

* **For New Websites:**
  > *"Build `[project name]` following `obulou-bootstrap-ui.md` strictly. Use Bootstrap 5.3.3 and Bootstrap Icons 1.13.1 via CDN, include the sticky navbar with the Auto/Light/Dark theme switcher, use the responsive card grid for tools/links, and write zero custom CSS beyond `.site-icon` and `.line-clamp-2`."*
* **For Modifying Existing UIs:**
  > *"Refactor this existing HTML/CSS interface to match `obulou-bootstrap-ui.md`. Strip all custom stylesheets and third-party CSS frameworks, replace them with stock Bootstrap 5.3.3 utility classes and components defined in the spec, and implement the `data-bs-theme` switcher."*
