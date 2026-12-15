# Web App Modularity & Configuration Declaration
**Target Audience:** AI Code Generators, LLMs, and Vibe-Coding Assistants  
**Enforcement Level:** MANDATORY

---

## 1. Core Philosophy
When generating or modifying web applications, **hardcoding application identity, branding, configuration, or magic values across multiple files is strictly prohibited.** 

An application must be built around a **Single Source of Truth (SSOT)**. If a human user decides to rename the app, change its primary theme color, or update its API endpoints, they must only have to edit **one configuration file**, and the entire application (HTML `<title>`, headers, footers, metadata, and UI components) must update automatically.

---

## 2. The Universal App Identity Rule ("Title Means Title")
You must never hardcode the application's name, title, description, or version directly into HTML tags (e.g., `<title>My App</title>`), JSX/TSX templates, or multiple JS files.

### Implementation Mandate:
1. **Create a Central Config File:** Immediately establish a dedicated configuration file at the root or `src/config/` level (e.g., `app.config.js`, `app.config.ts`, or `config.json`).
2. **Define Universal Keys:** Use standardized, unambiguous keys. "Title" means title—do not create fragmented keys like `headerTitle`, `browserTitle`, `navBrandText`, and `footerName` unless explicitly requested. Use one master `title` property.
3. **Dynamic Injection:**
   * **For Vanilla HTML/JS:** Leave `<title></title>` empty or use a placeholder in `index.html`. Write an initialization script that imports `config` and dynamically sets `document.title = config.title`, as well as populating any DOM elements marked with `data-app-title`.
   * **For Frameworks (React, Vue, Svelte, Next.js, etc.):** Import the config object into the root layout/component and bind `<title>{appConfig.title}</title>` and UI headers directly to `appConfig.title`.

### Example `app.config.js` Structure:
```javascript
export const APP_CONFIG = {
  // Universal Identity (Change once, updates everywhere)
  title: "Project Nexus",
  shortTitle: "Nexus", // Only used if UI space is strictly constrained (e.g., mobile icon)
  tagline: "Next-generation workflow orchestration",
  version: "1.0.0",
  url: "https://projectnexus.example.com",
  
  // Universal Branding & Defaults
  author: "Creator Name",
  supportEmail: "support@example.com",
  defaultTheme: "dark",
  
  // Feature Toggles
  features: {
    enableAnalytics: false,
    enableBetaUI: true
  }
};
```

---

## 3. Architectural Modularity Rules

To keep the codebase clean, readable, and easy to iterate on during vibe-coding sessions, adhere to the following structural boundaries:

### A. Separation of Data, Logic, and Presentation
* **Configuration (`/config`):** Static metadata, feature flags, environment mappings, and theme constants.
* **Constants & Copy (`/constants` or `/locales`):** UI labels, error messages, and static text arrays. Do not bury large text blocks inside component logic.
* **Services & API (`/services`):** All `fetch`, Axios, or SDK calls must live here. UI components must never construct raw API URLs.
* **State & Logic (`/hooks` or `/store`):** Business logic, data transformations, and state management.
* **UI Components (`/components`):** Purely presentational where possible. Components receive data via props or clean hooks.

### B. Zero Magic Strings & Numbers
* Never scatter hardcoded strings (like `"admin"`, `"https://api.v1..."`, or `"#3b82f6"`) across multiple files.
* Extract repeated values into `APP_CONFIG` or a dedicated `constants` file.

### C. Environment & Secret Agnosticism
* Never hardcode API keys, database URLs, or third-party tokens.
* Always read from environment variables (e.g., `import.meta.env.VITE_API_URL` or `process.env.NEXT_PUBLIC_API_URL`) and map them cleanly inside the central config file with safe fallbacks.

---

## 4. Vibe-Coding Execution Checklist
Before outputting any code or concluding a generation step, verify the following:

- [ ] **The Rename Test:** If the user asks to change the app's name tomorrow, can they do it by changing **one single line** in one config file?
- [ ] **HTML Cleanliness:** Are `<title>`, `<meta name="description">`, and `<h1>` brand headers dynamically fed from the central config rather than hardcoded?
- [ ] **Decoupled Logic:** Is business logic separated from UI rendering?
- [ ] **Config-First Scaffolding:** Was the central configuration file created *first* before building out the UI components?
- [ ] **Companion Declarations:** Follow `open-graph-preview-declaration.md` (if present) for social preview cards and link embeds.

---

## 5. Instructions for AI Assistants Reading This File
1. **Acknowledge & Obey:** Treat this document as your foundational architectural constraint for this repository.
2. **Refactor on Sight:** If you encounter hardcoded app titles or duplicated metadata in existing files while working on a task, automatically refactor them to pull from the central config file.
3. **Keep It Simple:** Do not over-engineer with complex dependency injection frameworks. Use simple, native ES module exports (`export const APP_CONFIG = ...`) or JSON files that any part of the stack can easily import.
