# Open Graph & Social Preview Card Declaration
**Target Audience:** AI Code Generators, LLMs, and Vibe-Coding Assistants  
**Enforcement Level:** MANDATORY

---

## 1. Core Philosophy
When generating or updating web applications, **Open Graph (`og:*`), Twitter/X Cards (`twitter:*`), and link preview metadata must never be hardcoded or neglected.** 

Whenever a user shares a link to the application on Discord, WhatsApp, X (Twitter), Slack, Telegram, or iMessage, it must render a rich, accurate, and properly sized preview card that automatically inherits its identity from the app's Single Source of Truth (`APP_CONFIG`).

---

## 2. Inheritance & Zero-Duplication Mandate
Do not force the developer to type the app's title, tagline, or domain multiple times across HTML files and config objects.

1. **Inherit Primary Identity:**
   * `og:title` and `twitter:title` **MUST** automatically inherit from `APP_CONFIG.title`.
   * `og:description` and `twitter:description` **MUST** automatically inherit from `APP_CONFIG.tagline` (or `description`).
   * `og:url` **MUST** inherit from `APP_CONFIG.url`.
2. **Centralize Social-Specific Overrides:**
   * Keep social-specific assets (like `ogImage`, `twitterCard`, and `twitterHandle`) inside a dedicated `social` or `seo` block within the central config file—never scattered inside `<head>` tags.

### Example Config Extension (`app.config.js`):
```javascript
export const APP_CONFIG = {
  title: "Project Nexus",
  tagline: "Next-generation workflow orchestration",
  url: "https://projectnexus.example.com",

  social: {
    // Inherited automatically—no manual duplication needed
    get ogTitle() { return APP_CONFIG.title; },
    get ogDescription() { return APP_CONFIG.tagline; },
    get ogUrl() { return APP_CONFIG.url; },

    // Social Preview Card Specifics
    ogImage: "/og-preview.png", // Recommended: 1200x630px
    ogImageAlt: "Project Nexus Social Preview",
    ogType: "website",
    twitterCard: "summary_large_image",
    twitterHandle: "@projectnexus"
  }
};
```

---

## 3. Crawler-Safe Rendering Rule (CRITICAL)
Social media scrapers (Discordbot, Twitterbot, WhatsApp, Slackbot, Facebook External Hit) **do not execute client-side JavaScript**. 

* **NEVER** rely solely on client-side `document.createElement('meta')` or `useEffect` to inject Open Graph tags. If you do, link previews will appear blank.
* **SSR / Meta-Frameworks (Next.js, Nuxt, SvelteKit, Astro):** Bind the framework's server-rendered metadata API directly to `APP_CONFIG`.
* **Static / Client-Side SPAs (Vite, Vanilla HTML):** Inject the `APP_CONFIG.social` values into `index.html` at **build-time** (e.g., via `vite-plugin-html` or a lightweight pre-build script) so the raw HTML served over HTTP already contains populated `<meta>` tags.

---

## 4. Required Meta Tag Blueprint
Every public-facing entry page must output the following complete tag set, dynamically populated from `APP_CONFIG`:

```html
<!-- Primary Meta Tags -->
<title>{{ APP_CONFIG.title }}</title>
<meta name="title" content="{{ APP_CONFIG.title }}" />
<meta name="description" content="{{ APP_CONFIG.tagline }}" />

<!-- Open Graph / Facebook / Discord / WhatsApp -->
<meta property="og:type" content="{{ APP_CONFIG.social.ogType }}" />
<meta property="og:url" content="{{ APP_CONFIG.social.ogUrl }}" />
<meta property="og:title" content="{{ APP_CONFIG.social.ogTitle }}" />
<meta property="og:description" content="{{ APP_CONFIG.social.ogDescription }}" />
<meta property="og:image" content="{{ APP_CONFIG.url }}{{ APP_CONFIG.social.ogImage }}" />
<meta property="og:image:alt" content="{{ APP_CONFIG.social.ogImageAlt }}" />

<!-- Twitter / X -->
<meta name="twitter:card" content="{{ APP_CONFIG.social.twitterCard }}" />
<meta name="twitter:url" content="{{ APP_CONFIG.social.ogUrl }}" />
<meta name="twitter:title" content="{{ APP_CONFIG.social.ogTitle }}" />
<meta name="twitter:description" content="{{ APP_CONFIG.social.ogDescription }}" />
<meta name="twitter:image" content="{{ APP_CONFIG.url }}{{ APP_CONFIG.social.ogImage }}" />
```

---

## 5. Asset & URL Standards
1. **Absolute Image URLs:** Many social crawlers ignore relative paths like `/og-preview.png`. Always resolve `og:image` and `twitter:image` to an **absolute HTTPS URL** by combining `APP_CONFIG.url` + `APP_CONFIG.social.ogImage`.
2. **Standard Dimensions:** When generating placeholder preview assets or SVG-to-PNG social cards, default to the universal `1200 x 630` pixels (`1.91:1` aspect ratio).
3. **Default Placeholder Asset:** If the project does not yet have a preview image, generate a clean placeholder SVG/PNG in `public/og-preview.png` (or document its exact expected path) so there are never broken `404` preview images.

---

## 6. Vibe-Coding Execution Checklist
Before finishing any task involving app setup, routing, or SEO/metadata:

- [ ] **Zero Hardcoded OG Tags:** Are all `og:*` and `twitter:*` tags fed from `APP_CONFIG`?
- [ ] **Crawler-Safe Output:** Can a basic `curl` request (without running JS) see the populated `og:title`, `og:description`, and `og:image` tags in the HTML response?
- [ ] **Absolute Image Path:** Does `og:image` resolve to a full `https://...` URL?
- [ ] **Dynamic Route Overrides:** If the app has sub-pages (e.g., `/blog/[slug]` or `/item/[id]`), do those pages cleanly override `og:title` and `og:description` while falling back to `APP_CONFIG` defaults?
