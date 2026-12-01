# Kalvin's Material UI

This is my single source of truth for every UI I build. Paste it into any AI coding prompt, or keep it in the project root. If the AI wants to do something different from this file, this file wins.

Based on the code in `kalvin-one-frontend` (kalvin.one) and `obulou-app-portal` (obulou.org).

---

## 0. What this style is

This is **Material Design 3 (M3)** written as plain CSS custom properties (variables) on plain HTML pages. It is not the React MUI library. There is no React, Tailwind, or Bootstrap in this style.

If a future project uses React, the same tokens, fonts, shapes and component rules still apply. Only the markup changes.

---

## 1. Golden rules

1. **Use the tokens only.** Never write a hex colour, a font name, or a shape value directly inside a component. Always write `var(--md-sys-...)`. The only place hex values appear is the token block in section 3.
2. **Same font pair everywhere.** Plus Jakarta Sans for headings and labels. Roboto for body text. Roboto Mono for code.
3. **Pills for small controls, rounded boxes for big surfaces.** Buttons, chips, icon buttons, avatars and theme switchers are pill-shaped (`--md-sys-shape-full`). Cards, popovers and modals are rounded rectangles.
4. **Every interactive element has a focus ring.** `2px solid var(--md-sys-color-primary)` with an offset. Never remove it.
5. **Every screen works in light and dark.** Test both before shipping.
6. **Respect reduced motion.** Include the `prefers-reduced-motion` block in section 3.
7. **No other UI library** (Tailwind, Bootstrap, MUI, etc.) unless the project already uses it.
8. **British English in all UI text.** For example: "Colour Theme", "centre", "favourite", "customise".
9. **Plain labels.** Short words. No jargon. Section headings are typed in normal case and shown in capitals by CSS (see section 4).
10. **Do not add decoration that is not asked for.** No gradients, no extra illustrations, no animations beyond the ones listed in section 7.

---

## 2. Where it is used

| Project | Notes |
|---|---|
| `kalvin-one-frontend` (kalvin.one) | Main link page, blog page. Uses the reference values in this guide. |
| `obulou-app-portal` (obulou.org) | App launcher portal. Same tokens, plus the status colours in section 3. |

Where the two projects differ slightly, this guide uses the values from the main page. Differences are listed in section 12.

---

## 3. Colour and shape tokens

### 3.1 Colour tokens

| Token | Light | Dark | Used for |
|---|---|---|---|
| `--md-sys-color-background` | `#f9f9ff` | `#111318` | Page background |
| `--md-sys-color-on-background` | `#1a1b20` | `#e2e2e9` | Body text |
| `--md-sys-color-surface` | `#f9f9ff` | `#111318` | Base surface |
| `--md-sys-color-surface-container-lowest` | `#ffffff` | `#0c0e13` | Raised inputs (rarely used) |
| `--md-sys-color-surface-container-low` | `#f3f3fa` | `#191c20` | Avatar background, menu button, status box |
| `--md-sys-color-surface-container` | `#ededf4` | `#1e2025` | Spare level, use if you need a step between low and high |
| `--md-sys-color-surface-container-high` | `#e7e8ee` | `#282a2f` | Popover menu, modal |
| `--md-sys-color-surface-container-highest` | `#e2e2e9` | `#33353a` | Inline code background |
| `--md-sys-color-primary` | `#005ac1` | `#adc6ff` | Focus ring, primary buttons, hover border |
| `--md-sys-color-on-primary` | `#ffffff` | `#002e69` | Text on primary buttons |
| `--md-sys-color-primary-container` | `#d8e2ff` | `#004494` | App tile background |
| `--md-sys-color-on-primary-container` | `#001a41` | `#d8e2ff` | Icon and text on app tiles |
| `--md-sys-color-secondary` | `#535f70` | `#bbc7db` | Rarely used |
| `--md-sys-color-on-secondary` | `#ffffff` | `#253140` | Rarely used |
| `--md-sys-color-secondary-container` | `#d7e3f7` | `#3b4858` | Chips, active menu item, tonal buttons, tile hover |
| `--md-sys-color-on-secondary-container` | `#101c2b` | `#d7e3f7` | Text on the containers above |
| `--md-sys-color-on-surface` | `#1a1b20` | `#e2e2e9` | Titles, menu text |
| `--md-sys-color-on-surface-variant` | `#44474f` | `#c4c6d0` | Secondary text, section labels, meta text |
| `--md-sys-color-outline` | `#74777f` | `#8e9099` | Theme switcher border |
| `--md-sys-color-outline-variant` | `#c4c6d0` | `#44474f` | Borders, dividers, row lines |
| `--md-sys-color-status-ok` | `#146c2e` | `#6dd58c` | Status dot (obulou only) |
| `--md-sys-color-status-ok-container` | `#c4eed0` | `#0f5223` | Status dot halo (obulou only) |

### 3.2 Shadows

| Token | Light | Dark |
|---|---|---|
| `--md-sys-shadow-menu` | `0 4px 16px rgba(0, 0, 0, 0.12), 0 1px 4px rgba(0, 0, 0, 0.08)` | `0 8px 24px rgba(0, 0, 0, 0.45), 0 2px 6px rgba(0, 0, 0, 0.32)` |
| `--md-sys-shadow-tile` | `0 2px 6px rgba(0, 26, 65, 0.08)` | `0 2px 8px rgba(0, 0, 0, 0.28)` |
| `--md-sys-shadow-tile-hover` | `0 6px 16px rgba(0, 26, 65, 0.14)` | `0 8px 20px rgba(0, 0, 0, 0.42)` |

### 3.3 Shape and motion tokens (same in both themes)

| Token | Value | Used for |
|---|---|---|
| `--md-sys-shape-xs` | `6px` | Inline code, small corners |
| `--md-sys-shape-sm` | `12px` | Menu links, focus corners on rows |
| `--md-sys-shape-md` | `16px` | Spare, use if a mid-size corner is needed |
| `--md-sys-shape-lg` | `20px` | Popover menu, link focus corners |
| `--md-sys-shape-xl` | `28px` | Modal, status box |
| `--md-sys-shape-full` | `9999px` | Buttons, chips, avatars, icon buttons, theme switcher |
| `--md-sys-motion-standard` | `cubic-bezier(0.2, 0, 0, 1)` | Every transition |

### 3.4 Starter CSS (paste this at the top of every new project)

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@500;600;700&family=Roboto+Mono:wght@400;500&family=Roboto:wght@400;500;700&display=swap" rel="stylesheet" />

<!-- Put this BEFORE the stylesheet so the theme is set before paint (no flash) -->
<script>
  (function () {
    const saved = localStorage.getItem('kalvin_theme') || 'auto';
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    const resolved = saved === 'auto' ? (prefersDark ? 'dark' : 'light') : saved;
    document.documentElement.setAttribute('data-theme', resolved);
    document.documentElement.setAttribute('data-theme-mode', saved);
  })();
</script>

<style>
  :root {
    --md-sys-color-background: #f9f9ff;
    --md-sys-color-on-background: #1a1b20;
    --md-sys-color-surface: #f9f9ff;
    --md-sys-color-surface-container-lowest: #ffffff;
    --md-sys-color-surface-container-low: #f3f3fa;
    --md-sys-color-surface-container: #ededf4;
    --md-sys-color-surface-container-high: #e7e8ee;
    --md-sys-color-surface-container-highest: #e2e2e9;

    --md-sys-color-primary: #005ac1;
    --md-sys-color-on-primary: #ffffff;
    --md-sys-color-primary-container: #d8e2ff;
    --md-sys-color-on-primary-container: #001a41;

    --md-sys-color-secondary: #535f70;
    --md-sys-color-on-secondary: #ffffff;
    --md-sys-color-secondary-container: #d7e3f7;
    --md-sys-color-on-secondary-container: #101c2b;

    --md-sys-color-on-surface: #1a1b20;
    --md-sys-color-on-surface-variant: #44474f;
    --md-sys-color-outline: #74777f;
    --md-sys-color-outline-variant: #c4c6d0;

    --md-sys-color-status-ok: #146c2e;
    --md-sys-color-status-ok-container: #c4eed0;

    --md-sys-shadow-menu: 0 4px 16px rgba(0, 0, 0, 0.12), 0 1px 4px rgba(0, 0, 0, 0.08);
    --md-sys-shadow-tile: 0 2px 6px rgba(0, 26, 65, 0.08);
    --md-sys-shadow-tile-hover: 0 6px 16px rgba(0, 26, 65, 0.14);

    --md-sys-shape-xs: 6px;
    --md-sys-shape-sm: 12px;
    --md-sys-shape-md: 16px;
    --md-sys-shape-lg: 20px;
    --md-sys-shape-xl: 28px;
    --md-sys-shape-full: 9999px;
    --md-sys-motion-standard: cubic-bezier(0.2, 0, 0, 1);
  }

  [data-theme="dark"] {
    --md-sys-color-background: #111318;
    --md-sys-color-on-background: #e2e2e9;
    --md-sys-color-surface: #111318;
    --md-sys-color-surface-container-lowest: #0c0e13;
    --md-sys-color-surface-container-low: #191c20;
    --md-sys-color-surface-container: #1e2025;
    --md-sys-color-surface-container-high: #282a2f;
    --md-sys-color-surface-container-highest: #33353a;

    --md-sys-color-primary: #adc6ff;
    --md-sys-color-on-primary: #002e69;
    --md-sys-color-primary-container: #004494;
    --md-sys-color-on-primary-container: #d8e2ff;

    --md-sys-color-secondary: #bbc7db;
    --md-sys-color-on-secondary: #253140;
    --md-sys-color-secondary-container: #3b4858;
    --md-sys-color-on-secondary-container: #d7e3f7;

    --md-sys-color-on-surface: #e2e2e9;
    --md-sys-color-on-surface-variant: #c4c6d0;
    --md-sys-color-outline: #8e9099;
    --md-sys-color-outline-variant: #44474f;

    --md-sys-color-status-ok: #6dd58c;
    --md-sys-color-status-ok-container: #0f5223;

    --md-sys-shadow-menu: 0 8px 24px rgba(0, 0, 0, 0.45), 0 2px 6px rgba(0, 0, 0, 0.32);
    --md-sys-shadow-tile: 0 2px 8px rgba(0, 0, 0, 0.28);
    --md-sys-shadow-tile-hover: 0 8px 20px rgba(0, 0, 0, 0.42);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: "Roboto", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    background-color: var(--md-sys-color-background);
    color: var(--md-sys-color-on-background);
    line-height: 1.5;
    min-height: 100vh;
    -webkit-font-smoothing: antialiased;
    transition: background-color 0.25s var(--md-sys-motion-standard),
                color 0.25s var(--md-sys-motion-standard);
  }

  .container {
    max-width: 780px;
    margin: 0 auto;
    padding: 2rem 1.25rem 5rem;
  }

  code {
    font-family: "Roboto Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 0.84em;
    background-color: var(--md-sys-color-surface-container-highest);
    color: var(--md-sys-color-on-surface);
    padding: 0.14em 0.42em;
    border-radius: var(--md-sys-shape-xs);
  }

  :focus-visible {
    outline: 2px solid var(--md-sys-color-primary);
    outline-offset: 2px;
  }

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
      transition-duration: 0.01ms !important;
      animation-duration: 0.01ms !important;
    }
  }
</style>
```

### 3.5 Theme switching

- Three modes: `auto`, `light`, `dark`.
- The choice is saved under the key `kalvin_theme` in `localStorage`.
- `auto` follows the device setting (`prefers-color-scheme`).
- The `data-theme` attribute on `<html>` is what the CSS reads.
- `localStorage` is fine on static sites like these. It does **not** work in Claude artifacts. In artifacts, keep the theme in React state instead.

---

## 4. Typography

### 4.1 Type roles

| Role | Font | Weight | Size | Other |
|---|---|---|---|---|
| Profile name / page title | Plus Jakarta Sans | 700 | 1.45rem | `letter-spacing: -0.015em`, `line-height: 1.2` |
| Brand name (top bar) | Plus Jakarta Sans | 700 | 1.25rem | `letter-spacing: -0.015em`, single line with ellipsis |
| Section label | Plus Jakarta Sans | 700 | 0.8rem | `text-transform: uppercase`, `letter-spacing: 0.04em`, colour on-surface-variant |
| Item title (list rows) | Plus Jakarta Sans | 700 | 0.98rem | Colour on-surface |
| Tile label | Plus Jakarta Sans | 600 | 0.8125rem | `line-height: 1.3`, max 2 lines |
| Body text | Roboto | 400 | 1rem | `line-height: 1.5` (use 1.65 for long articles) |
| Bio / intro | Roboto | 400 | 0.935rem | Colour on-surface-variant, `max-width: 52ch` |
| Button text | Roboto | 600 | 0.875rem | |
| Menu item | Roboto | 500 | 0.875rem | Active item weight 600 |
| Chip text | Roboto | 500 | 0.78rem | |
| Meta / small print | Roboto | 400 | 0.78rem to 0.82rem | Colour on-surface-variant, `opacity: 0.88` |
| Code | Roboto Mono | 400 | 0.84em | See `code` in the starter CSS |

### 4.2 Typography rules

- Use `rem` for text sizes, not `px`.
- Keep line length around 52 to 60 characters for short intros, and around 70 for articles.
- Section labels are written in normal case in the HTML. CSS makes them uppercase.
- Do not use more than three font sizes on one screen, not counting the page title.

---

## 5. Layout

| Thing | Value |
|---|---|
| Main container | `max-width: 780px`, centred with `margin: 0 auto` |
| Article container | `max-width: 720px` |
| Container padding | `2rem 1.25rem 5rem` (under 520px, top padding becomes `1.5rem`) |
| Header | Flex row, `justify-content: space-between`, `gap: 1rem`, bottom padding `2rem` |
| Gap between sections | `2rem` to `2.5rem` |
| Gap inside a section | `0.65rem` |
| Footer | `margin-top: 3rem`, top border, `0.82rem` text, flex row with space between |

### 5.1 Breakpoints

| Width | What changes |
|---|---|
| `max-width: 640px` | App tile grid goes to 4 columns. Tiles become 66px. Update rows stack vertically. |
| `max-width: 520px` | Profile hero stacks vertically. Avatar becomes 72px. Modal slides up from the bottom. |
| `max-width: 380px` | App tile grid goes to 3 columns. |

---

## 6. Components

### 6.1 Avatar

- 84px circle (72px under 520px).
- `border: 2px solid var(--md-sys-color-outline-variant)`.
- Background `surface-container-low`.
- Shadow `--md-sys-shadow-tile`.
- Image is `object-fit: cover`.

### 6.2 Icon button (top-right menu trigger)

- 48px circle with `border-radius: var(--md-sys-shape-full)`.
- `border: 1px solid var(--md-sys-color-outline-variant)`.
- Background `surface-container-low`.
- Hover: a state layer. Add a `::before` overlay in `on-surface` at `opacity: 0.08`.
- When open (`aria-expanded="true"`): border becomes primary.
- Icon is a 22px SVG, stroke width 2.2, using `currentColor`.

```html
<button type="button" class="menu-btn" id="menu-toggle"
        aria-haspopup="true" aria-expanded="false"
        aria-controls="site-menu" aria-label="Open menu">
  <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor"
       stroke-width="2.2" stroke-linecap="round" aria-hidden="true">
    <line x1="3" y1="6" x2="21" y2="6"/>
    <line x1="3" y1="12" x2="21" y2="12"/>
    <line x1="3" y1="18" x2="21" y2="18"/>
  </svg>
</button>
```

### 6.3 Popover menu

- Positioned under the trigger: `top: calc(100% + 0.55rem)`, `right: 0`, `z-index: 50`.
- `min-width: 268px`.
- Background `surface-container-high`, border `1px solid outline-variant`.
- Radius `--md-sys-shape-lg` (20px), shadow `--md-sys-shadow-menu`.
- Padding `0.6rem`, gap `0.45rem`.
- Closed: `opacity: 0`, `transform: translateY(-6px) scale(0.97)`, `pointer-events: none`.
- Open (`.open` class): `opacity: 1`, `transform: none`, `pointer-events: auto`.
- `transform-origin: top right`. Transition `0.18s`.

Menu items:
- Radius `--md-sys-shape-sm` (12px), padding `0.7rem 0.85rem`, text 0.875rem weight 500.
- Hover: a state layer at `opacity: 0.08`.
- Current page: `aria-current="page"`, background `secondary-container`, text `on-secondary-container`, weight 600.
- Dividers: 1px line in `outline-variant`, `opacity: 0.6`, margin `0.1rem 0.4rem`.

### 6.4 Theme switcher (inside the menu)

- Label "Colour Theme": 0.75rem, weight 600, uppercase, letter spacing 0.03em, on-surface-variant.
- Three equal columns in one pill: `height: 36px`, `border: 1px solid outline`, radius full, `overflow: hidden`.
- Each button separated by a 1px `outline` line.
- Active button shows a check icon (14px). Use `aria-pressed` for state.

### 6.5 Chip

- Pill (`--md-sys-shape-full`), background `secondary-container`, text `on-secondary-container`.
- Padding `0.22rem 0.72rem`, text 0.78rem weight 500.
- Use for short facts like pronouns or tags. Do not use chips as buttons.

### 6.6 App tile grid (launcher)

Desktop: 5 columns. 640px and below: 4 columns. 380px and below: 3 columns.

Grid: `gap: 1.35rem 0.75rem`, `justify-items: center`, list with no bullets.

Each item:
- Max width 116px.
- Link wraps the tile and the label. Radius `lg`. Padding `0.25rem 0.2rem`.
- Focus ring: 2px primary, `outline-offset: 4px`.

Tile:
- 74px square (66px under 640px), radius 22px (20px under 640px).
- Background `primary-container`, icon and text `on-primary-container`.
- Border `1px solid outline-variant`, shadow `--md-sys-shadow-tile`.
- Icon: 34px SVG, stroke width 1.9, round caps and joins, `stroke: currentColor`.
- Hover: lift `translateY(-2px)`, background `secondary-container`, border primary, shadow `--md-sys-shadow-tile-hover`.
- Press: `scale(0.93)`.

Label:
- Plus Jakarta Sans 600, 0.8125rem, centred, top margin 0.55rem.
- Clamp to 2 lines with `-webkit-line-clamp: 2`.

Info badge (optional):
- 26px round button at the top-right corner of the tile (24px under 640px).
- Small icon, 14px.

```html
<ul class="launcher-grid">
  <li class="launcher-item">
    <a class="launcher-link" href="https://example.com">
      <span class="launcher-tile">
        <svg viewBox="0 0 24 24" aria-hidden="true"><!-- icon --></svg>
      </span>
      <span class="launcher-label">Example</span>
    </a>
  </li>
</ul>
```

### 6.7 Category group

- A `<section>` with an `<h2>` label, then the grid.
- Groups stack with a `2rem` gap.
- Use the section label style from section 4.1.

### 6.8 Modal (app details)

- Backdrop: fixed, full screen, `rgba(0, 0, 0, 0.48)`, `z-index: 80`, centred, padding `1.25rem`.
- Hidden by default. Fades in with `.open`, `0.2s`.
- Modal card: `max-width: 420px`, background `surface-container-high`, border `1px solid outline-variant`, radius `xl` (28px), shadow `--md-sys-shadow-menu`, padding `1.5rem`.
- Enters with `translateY(10px) scale(0.97)` to rest, `0.22s`.
- Under 520px: the backdrop aligns to the bottom with padding `0.75rem`. It works like a bottom sheet.
- Header row: icon (56px, radius 17px, primary-container), title and host, close button on the right.
- Actions row at the bottom: buttons share the width equally.

### 6.9 Buttons

| Type | Background | Text | Height | Padding | Radius |
|---|---|---|---|---|---|
| Primary | `primary` | `on-primary` | 42px | `0 1.15rem` | full |
| Tonal | `secondary-container` | `on-secondary-container` | 42px | `0 1.15rem` | full |
| Retry / small primary | `primary` | `on-primary` | 40px | `0 1.5rem` | full |

- Text: Roboto 600, 0.875rem, `letter-spacing: 0.01em` on small buttons.
- Hover: primary buttons use `opacity: 0.92`. Do not change colour on hover.
- Focus: standard focus ring.
- Use only one primary button per block.

### 6.10 List rows (updates or links)

- Flex row, `justify-content: space-between`, `align-items: center`, gap `1.25rem`.
- Padding `0.95rem 0.35rem`.
- Top border `1px solid outline-variant`. The first row has the same line under the section label.
- Title: Plus Jakarta Sans 700, 0.98rem.
- Meta line: Roboto 0.78rem, on-surface-variant, with a small gap between items.
- Right side: a call to action that fades in on hover.
- Under 640px: stack the row vertically, align to the start.

### 6.11 Status box

- Background `surface-container-low`, radius `xl` (28px).
- Padding `2.25rem 1.5rem`, text centred, colour on-surface-variant.
- Use for empty states, loading states, and errors.
- Error or retry: one primary button below the text, with `margin-top: 1rem`.

### 6.12 Status dot

- 8px circle, `status-ok` colour.
- 3px halo using `status-ok-container` (`box-shadow: 0 0 0 3px ...`).
- Use only for "online" or "working" states.

### 6.13 Footer

- `margin-top: 3rem`, top border `1px solid outline-variant`, padding-top `1.25rem`.
- Text 0.82rem, on-surface-variant.
- Left: small brand mark (18px). Right: links or copyright.

---

## 7. Motion

| Use | Duration | Easing |
|---|---|---|
| Hover on tiles, buttons, menu items | 0.18s to 0.2s | `--md-sys-motion-standard` |
| Menu open and close | 0.18s | `--md-sys-motion-standard` |
| Modal open and close | 0.2s to 0.22s | `--md-sys-motion-standard` |
| Theme colour change on body | 0.25s | `--md-sys-motion-standard` |
| Press feedback on tiles | 0.2s, `scale(0.93)` | `--md-sys-motion-standard` |
| Skeleton pulse (loading) | Keyframe `m3-pulse` | Keep subtle |

Rules:
- Never animate layout properties (width, height, top). Animate `transform`, `opacity`, and colour only.
- No bouncing, no spinning logos, no scroll-jacking.
- Always include the `prefers-reduced-motion` block from section 3.4.

---

## 8. Accessibility

- Every icon-only button has `aria-label` and `title`.
- Menus use `role="menu"` and `role="menuitem"`.
- The current page link has `aria-current="page"`.
- Toggle buttons use `aria-expanded` (menus) or `aria-pressed` (switches).
- Decorative SVGs have `aria-hidden="true"`.
- Images have real `alt` text.
- Keep text contrast high. Use the on-colour tokens for text on coloured backgrounds.
- Tap targets are 44px where possible. The small info badge is the only exception.

---

## 9. Vibe coding prompt (paste this into any AI tool)

```
Build this UI following "Kalvin's Material UI.md" exactly.

- Use only the CSS custom properties (--md-sys-*) from the file. Do not write hex colours, font names, or shape values inside components.
- Use Plus Jakarta Sans for headings and labels, Roboto for body, Roboto Mono for code.
- Support light, dark and auto themes with the data-theme attribute and the kalvin_theme key.
- Use the menu, tile grid, list row, modal and button patterns from the file.
- Pill shapes for buttons, chips and icon buttons. Rounded boxes for cards, popovers and modals.
- Include a visible focus ring on every interactive element.
- Include the prefers-reduced-motion block.
- Do not add any UI library (no Tailwind, no Bootstrap, no MUI).
- All UI text in British English.
- No extra decoration, gradients, or animations beyond the file.
```

---

## 10. Checklist before I ship

- [ ] No hex colours outside the token block
- [ ] No `px` for font sizes
- [ ] Headings use Plus Jakarta Sans, body uses Roboto
- [ ] Buttons and chips are pills
- [ ] Focus ring visible on every link, button and tile (test with the Tab key)
- [ ] Light, dark and auto themes all checked
- [ ] Checked at 380px, 520px, 640px and desktop widths
- [ ] Reduced motion block present
- [ ] Icon-only buttons have `aria-label`
- [ ] British spelling in every label
- [ ] No new UI library added

---

## 11. Things this guide does not cover yet

- React or Vue components. This guide covers plain HTML and CSS only.
- Forms, inputs and text fields. No input pattern has been set yet. Use the same border, radius and focus ring as the buttons until one is written.
- Tables and data grids.
- Toasts and snackbars.
- Dialogs with forms inside.

When I need one of these, I will add it here first, then build from it.

---

## 12. Known differences between the two projects

These are small. The guide above uses the main-page values.

| Item | kalvin-one-frontend | obulou-app-portal | Used in this guide |
|---|---|---|---|
| Main container width | 780px (blog 720px) | 820px | 780px |
| Tile shadow (light) | `0.08` on main page, `0.06` on blog | `0.08` | `0.08` |
| Status tokens | Not present | Present (`status-ok`, `status-ok-container`) | Included as optional |
| Secondary colour token | Present | Present | Included |
