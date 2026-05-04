# FORGE Code Review — Full Technical Report

**Project:** FORGE — JavaScript Utility Library for TRNT Travel  
**Version Reviewed:** 3.2.42  
**Repository:** `damon-ui/forge`  
**Review Date:** April 24, 2026

---

## Executive Summary

**Overall Risk Level: HIGH**

FORGE is a client-side JavaScript utility library and supporting module ecosystem for a travel SaaS application. The codebase is well-organized and functional, but contains several security issues that need immediate attention — most critically, **hardcoded production API keys and credentials committed directly in source code** served via public CDN.

| Category  | Issues Found |
| --------- | ------------ |
| Critical  | 2            |
| High      | 5            |
| Medium    | 6            |
| Low       | 4            |
| **Total** | **17**       |

---

## Critical Issues

### CRIT-1: Production API Key and Master Index ID Hardcoded in Source Code

**File:** `forge-utils.js`, lines 2219–2230  
**Risk Level:** CRITICAL

At the very bottom of `forge-utils.js`, production credentials are hardcoded and shipped to every client via public CDN:

```javascript
ForgeUtils.CONFIG = {
  jsonbin: {
    apiKey: "$2a$10$UNwYVv4X...", // REAL JSONBin API key
    masterIndex: "6914fec0ae596e708f556374", // REAL master index bin ID
  },
  workers: {
    ai: "https://trnt-ai-proxy.damon-be2.workers.dev/v1/messages",
    places: "https://trnt-places.damon-be2.workers.dev",
    unsplash: "https://trnt-unsplash.damon-be2.workers.dev",
    formspree: "https://formspree.io/f/mqawkrzw",
  },
  urls: {
    base: "https://forgetravel.co",
  },
};
```

**Real-world impact:** Anyone who views the page source or inspects the CDN URL can extract the JSONBin API key and master index ID. With these credentials, an attacker could:

- Read all trip data for all clients
- Modify or delete trip data
- Inject malicious content into trip records
- Exfiltrate client PII (names, emails, travel plans)

**Recommended fix:** Remove the hardcoded config block entirely. Credentials should be injected at runtime by the consuming application, or proxied through an authenticated backend:

```javascript
// Remove the hardcoded CONFIG override at the bottom of forge-utils.js entirely.
// Instead, consuming apps should configure at runtime:
ForgeUtils.configure({
  jsonbin: { apiKey: apiKeyFromEnv, masterIndex: indexFromEnv },
});
```

Additionally, **rotate the exposed JSONBin API key immediately** — it is already compromised since it's in a public GitHub repo served via CDN.

---

### CRIT-2: Supabase Anon Keys Hardcoded in Public Source File

**File:** `js/forge-auth.js`, lines 18–46  
**Risk Level:** CRITICAL

Production and development Supabase anon keys are hardcoded in the source:

```javascript
const ENV_CONFIG = {
  "forgehq.app": {
    url: "https://fcvsadmwtdfvapdmpcsv.supabase.co",
    key: "eyJhbGciOiJIUzI1NiIs...", // Production anon key
  },
  "dev.forge-saas.pages.dev": {
    url: "https://jlsqhjmyidplbianuhzh.supabase.co",
    key: "eyJhbGciOiJIUzI1NiIs...", // Dev anon key
  },
  // ... same dev key for localhost and 127.0.0.1
};
```

**Context:** Supabase anon keys are _designed_ to be public — they're equivalent to a public API key. However, this is only safe **if Row-Level Security (RLS) policies are properly configured** on every table. Without verifying the Supabase project's RLS policies, exposing these keys is a risk.

**Real-world impact:** If any table lacks RLS policies (or has overly permissive ones), anyone with the anon key can directly query the Supabase database and access, modify, or delete data for any organization.

**Recommended fix:**

1. Audit all Supabase RLS policies to confirm every table is protected
2. Move the environment detection to a build step or server-side config injection rather than shipping all environment URLs in client code
3. At minimum, remove the dev/localhost Supabase credentials from the production-distributed file

```javascript
// Better: detect environment and only include the relevant config
const SUPABASE_URL = document.querySelector(
  'meta[name="supabase-url"]',
)?.content;
const SUPABASE_ANON_KEY = document.querySelector(
  'meta[name="supabase-key"]',
)?.content;
```

---

## High Priority Issues

### HIGH-1: Cross-Site Scripting (XSS) via Unsanitized innerHTML

**Files:** `forge-utils.js`, `js/forge-detail-modal.js`, `js/forge-editable-cell.js`, `js/forge-image-modal.js`  
**Risk Level:** HIGH

Multiple locations use `innerHTML` with user-controlled or data-driven content without sanitization:

- `forge-utils.js` line 867: Toast messages — `<span>${message}</span>` — if `message` contains HTML, it will be rendered
- `forge-detail-modal.js` line 68: `contentEl.innerHTML = contentHTML` where `contentHTML` includes `options.title`, `options.photo`, `options.content`, and `options.features` — all caller-provided
- `forge-editable-cell.js` line 415: `this.element.innerHTML = this.formatDisplay(newValue)` — user-edited values rendered as HTML
- `forge-editable-cell.js` line 577: Calculated values rendered directly via innerHTML

**Real-world impact:** If trip data contains malicious HTML/JavaScript (e.g., a client name like `<img src=x onerror=alert(document.cookie)>`), it would execute in the browser of anyone viewing that trip. This could steal session tokens, redirect users, or deface the application.

**Recommended fix:** Use `textContent` instead of `innerHTML` for user data, or sanitize with DOMPurify:

```javascript
// Instead of:
element.innerHTML = userProvidedValue;

// Use:
element.textContent = userProvidedValue;

// Or if HTML is needed, sanitize first:
element.innerHTML = DOMPurify.sanitize(userProvidedValue);
```

---

### HIGH-2: postMessage with Wildcard Origin

**Files:** `forge-utils.js` line 800, `js/forge-embed.js` line 123  
**Risk Level:** HIGH

Messages are sent to parent windows using wildcard (`*`) origin:

```javascript
// forge-utils.js
window.parent.postMessage(
  {
    type: "FORGE_TOAST",
    payload: { message, type, duration },
  },
  "*",
);

// forge-embed.js
const origin = this.parentOrigin || "*";
window.parent.postMessage({ action, data }, origin);
```

**Real-world impact:** If the tool is embedded in a malicious iframe, the wildcard origin allows any parent page to receive these messages. While the data sent is relatively low-risk (toast messages, save notifications), it establishes a pattern that could leak sensitive data as the application grows.

**Recommended fix:** Always specify the expected parent origin:

```javascript
// forge-embed.js already tracks parentOrigin, but falls back to '*'
// Instead, refuse to send if origin is unknown:
if (!this.parentOrigin) {
  console.warn("[ForgeEmbed] Cannot send message: parent origin unknown");
  return;
}
window.parent.postMessage({ action, data }, this.parentOrigin);
```

---

### HIGH-3: Cloudflare Worker URLs Exposed Without Authentication

**Files:** `js/forge-email-modal.js` line 7, `js/forge-image-modal.js` lines 18–19, `js/forge-pdf.js` line 10, `forge-utils.js` lines 2224–2228  
**Risk Level:** HIGH

Multiple Cloudflare Worker endpoints are hardcoded and called without authentication:

| Worker         | URL                                        | Purpose                 |
| -------------- | ------------------------------------------ | ----------------------- |
| Email proxy    | `trnt-email-proxy.damon-be2.workers.dev`   | Sends emails via Resend |
| Image upload   | `forge-image-upload.damon-be2.workers.dev` | Uploads to R2 storage   |
| PDF generator  | `trnt-pdf.damon-be2.workers.dev`           | Generates PDFs          |
| Unsplash proxy | `trnt-unsplash.damon-be2.workers.dev`      | Searches Unsplash       |
| AI proxy       | `trnt-ai-proxy.damon-be2.workers.dev`      | Proxies AI requests     |
| Places         | `trnt-places.damon-be2.workers.dev`        | Places API              |

**Real-world impact:** Anyone who finds these URLs (they're in public source code) can:

- Send unlimited emails through the email proxy (spam abuse, phishing)
- Upload arbitrary files to R2 storage (storage cost abuse, hosting malicious content)
- Generate unlimited PDFs (compute cost abuse)
- Make unlimited AI API calls (cost abuse)

**Recommended fix:** Add authentication to all worker endpoints. At minimum, require a session token or API key that's validated server-side:

```javascript
// Workers should validate auth:
const response = await fetch(EMAIL_WORKER_URL, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${sessionToken}`, // Add auth
  },
  body: JSON.stringify(payload),
});
```

---

### HIGH-4: Email Sender Address Hardcoded and Visible

**File:** `js/forge-email-modal.js` line 175  
**Risk Level:** HIGH

The sender email address is hardcoded in the UI:

```javascript
footerText.textContent = `Email includes link to view ${footerLabels[...]}. Sent from damon@trnttravel.com`;
```

**Real-world impact:** This exposes a real email address in client-side code. Combined with the unauthenticated email worker (HIGH-3), an attacker could send emails that appear to come from this address to anyone.

**Recommended fix:** Remove the hardcoded email from client code. The sender address should be configured server-side in the Cloudflare Worker only.

---

### HIGH-5: No Input Validation on Worker API Calls

**Files:** `js/forge-email-modal.js`, `js/forge-image-modal.js`, `js/forge-pdf.js`  
**Risk Level:** HIGH

API calls to Cloudflare Workers send user input with minimal validation:

- **Email modal:** Only validates email format with a basic regex. No validation on subject length, message content, or URL parameters. No rate limiting.
- **Image upload:** Validates MIME type client-side only (`validTypes` array), but MIME types can be spoofed. No server-side validation visible.
- **PDF generator:** Sends the current page URL directly to the worker with no validation.

**Real-world impact:**

- Email: Could be used to send emails with malicious content or extremely long subjects/messages
- Image: Could upload non-image files by spoofing MIME type
- PDF: Could be used to trigger server-side request forgery (SSRF) if the worker fetches arbitrary URLs

**Recommended fix:** Implement server-side validation in all workers. Client-side validation is a UX convenience, not a security boundary:

```javascript
// Client-side validation is good for UX but not sufficient for security
// All validation must be duplicated server-side in the Cloudflare Workers
```

---

## Medium Priority Issues

### MED-1: No Content Security Policy (CSP) Headers

**Risk Level:** MEDIUM

There are no CSP headers configured anywhere in the codebase. Since this is a CDN-distributed library, CSP would need to be configured by the consuming application, but there's no documentation or guidance about recommended CSP settings.

**Recommended fix:** Add CSP recommendations to the README:

```
Recommended CSP for applications using FORGE:
Content-Security-Policy: default-src 'self'; script-src 'self' cdn.jsdelivr.net; connect-src 'self' api.jsonbin.io *.supabase.co *.workers.dev; img-src 'self' images.unsplash.com data:; style-src 'self' 'unsafe-inline'
```

---

### MED-2: Weak Email Validation

**Files:** `forge-utils.js` (ValidationUtils.isValidEmail), `js/forge-email-modal.js`  
**Risk Level:** MEDIUM

Email validation uses a basic regex: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`

This accepts many invalid email formats (e.g., `a@b.c`, `test@.com`, addresses with special characters that aren't properly handled).

**Recommended fix:** Use a more robust validation pattern or delegate to the HTML5 `type="email"` validation:

```javascript
isValidEmail(email) {
  if (!email) return false;
  // More robust pattern
  const emailRegex = /^[a-zA-Z0-9.!#$%&'*+/=?^_`{|}~-]+@[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?(?:\.[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)*$/;
  return emailRegex.test(email);
}
```

---

### MED-3: No Rate Limiting on Client-Side API Calls

**Risk Level:** MEDIUM

None of the API calls (JSONBin, Cloudflare Workers, Supabase) implement client-side rate limiting or debouncing. While server-side rate limiting is the real defense, client-side throttling prevents accidental abuse from rapid clicks or loops.

**Recommended fix:** Add debouncing to save operations and throttling to search operations:

```javascript
// Example: debounce save operations
let saveTimeout;
async function debouncedSave(data) {
  clearTimeout(saveTimeout);
  saveTimeout = setTimeout(() => actualSave(data), 500);
}
```

---

### MED-4: Error Messages May Leak Internal Details

**Files:** Multiple  
**Risk Level:** MEDIUM

Error messages from API calls are sometimes displayed directly to users:

```javascript
// forge-email-modal.js
throw new Error(errorData.error || `Failed to send email (${response.status})`);
// This error message is shown via showToast
```

HTTP status codes and server error messages could reveal internal architecture details to attackers.

**Recommended fix:** Show generic error messages to users, log detailed errors to console:

```javascript
console.error("Email send failed:", errorData);
ForgeUtils.UI.showToast("Failed to send email. Please try again.", "error");
```

---

### MED-5: Formspree Endpoint ID Exposed

**File:** `forge-utils.js` line 2228  
**Risk Level:** MEDIUM

The Formspree form ID (`mqawkrzw`) is hardcoded. While Formspree endpoints are designed to be public, exposing it in source code makes it easy for bots to spam the form.

**Recommended fix:** Add CAPTCHA or honeypot protection on the Formspree form, and consider moving the form ID to runtime configuration.

---

### MED-6: CSS Variable Duplication Across Files

**Files:** `css/forge-common.css`, `css/tool-comparison.css`, `css/forge-admin.css`  
**Risk Level:** MEDIUM (code quality)

The same CSS variables are defined in multiple files:

- `--trnt-bg`, `--trnt-accent`, `--btn-primary`, etc. are defined in both `forge-common.css` and `tool-comparison.css`
- `--forge-charcoal`, `--forge-orange`, etc. are defined in both `forge-common.css` and `forge-admin.css`

**Recommended fix:** Define all variables once in `forge-common.css` and remove duplicates from other files. Use `forge-common.css` as the single source of truth for the design system.

---

## Low Priority Issues

### LOW-1: No Test Coverage

**Risk Level:** LOW

There are no test files in the repository. The CHANGELOG references "100% pass rate" for v3.0.0, but no test framework or test files exist.

**Recommended fix:** Add a test framework (e.g., Vitest or Jest) and write tests for critical utility functions, especially date parsing, price calculations, and validation logic.

---

### LOW-2: Console Logging in Production Code

**Files:** All JS files  
**Risk Level:** LOW

Extensive `console.log` and `console.warn` statements throughout the codebase. While none appear to log sensitive data directly, they add noise to the browser console and could inadvertently expose internal state.

**Recommended fix:** Add a log level configuration and strip debug logs in production builds:

```javascript
const LOG_LEVEL = CONFIG.DEBUG ? "debug" : "warn";
```

---

### LOW-3: No Bundle Optimization

**Risk Level:** LOW

The library is served as individual unminified files via CDN. There's no build step, no minification, no tree-shaking, and no code splitting.

**Recommended fix:** Consider adding a build step with a bundler (esbuild, Rollup) to produce minified production builds. This reduces load time and makes source inspection slightly harder.

---

### LOW-4: `.gitignore` is Minimal

**File:** `.gitignore`  
**Risk Level:** LOW

The `.gitignore` only excludes `.DS_Store`. It should also exclude common sensitive files.

**Recommended fix:**

```gitignore
.DS_Store
.env
.env.*
node_modules/
*.log
.idea/
.vscode/
```

---

## Pros & Cons Analysis

### Pros

- Clean, well-organized IIFE module pattern with proper encapsulation
- Good separation of concerns (Date, Price, Metadata, Storage, UI, etc.)
- Retry logic with exponential backoff on API calls (v3.2.28)
- Race condition fix for Supabase session restoration (v3.2.42)
- Thoughtful embed mode with iframe communication
- Consistent error handling patterns with try/catch
- Good use of CSS custom properties for theming
- Comprehensive API documentation in README
- Active development with meaningful changelog

### Cons

- Production credentials hardcoded in public source code
- No test coverage
- No build/minification pipeline
- Extensive XSS surface via innerHTML usage
- Unauthenticated Cloudflare Worker endpoints
- No input sanitization on user-facing data
- Heavy console logging in production
- CSS duplication across files

---

## Risk Assessment

### Security Risk

| Risk                                        | Likelihood | Impact   | Priority  |
| ------------------------------------------- | ---------- | -------- | --------- |
| API key theft from public source            | Very High  | Critical | Immediate |
| XSS via unsanitized innerHTML               | Medium     | High     | High      |
| Worker endpoint abuse (email spam, storage) | High       | High     | High      |
| Data access via exposed Supabase keys       | Medium     | Critical | High      |
| postMessage interception                    | Low        | Medium   | Medium    |

### Technical Risk

| Risk                                    | Likelihood | Impact | Priority |
| --------------------------------------- | ---------- | ------ | -------- |
| No tests — regressions on changes       | High       | Medium | Medium   |
| No build pipeline — manual deployment   | Medium     | Low    | Low      |
| CSS conflicts from duplication          | Medium     | Low    | Low      |
| Bundle size growth without optimization | Low        | Low    | Low      |

### Business Risk

| Risk                                       | Likelihood | Impact   | Priority  |
| ------------------------------------------ | ---------- | -------- | --------- |
| Client data breach via exposed credentials | Medium     | Critical | Immediate |
| Reputation damage from email abuse         | Medium     | High     | High      |
| Cost overrun from worker abuse             | Medium     | Medium   | Medium    |
| Compliance issues (PII handling)           | Low        | High     | Medium    |

---

## Technology Stack Assessment

| Component      | Technology         | Version | Notes                              |
| -------------- | ------------------ | ------- | ---------------------------------- |
| Language       | JavaScript (ES6+)  | N/A     | No TypeScript                      |
| Module Pattern | IIFE               | N/A     | Browser globals, no ES modules     |
| Backend        | Supabase           | Unknown | Auth + Postgres                    |
| Storage        | JSONBin.io         | v3 API  | Trip data storage                  |
| CDN            | jsDelivr           | N/A     | Serves from GitHub                 |
| Workers        | Cloudflare Workers | N/A     | Email, PDF, AI, Images             |
| Image Storage  | Cloudflare R2      | N/A     | Via upload worker                  |
| CSS            | Vanilla CSS        | N/A     | Custom properties, no preprocessor |
| Build Tool     | None               | N/A     | No bundler, no minification        |
| Tests          | None               | N/A     | No test framework                  |
| Linting        | None               | N/A     | No ESLint config                   |
| CI/CD          | None visible       | N/A     | Manual git push to CDN             |

---

## Recommended Path Forward

### Phase 1: Immediate (This Week)

1. **Rotate the exposed JSONBin API key** — it's in a public repo
2. **Remove the hardcoded `ForgeUtils.CONFIG` block** from `forge-utils.js`
3. **Audit Supabase RLS policies** to confirm all tables are protected
4. **Add authentication to Cloudflare Workers** — at minimum, validate a session token

### Phase 2: Short-Term (2–4 Weeks)

5. **Sanitize all innerHTML usage** — switch to `textContent` or add DOMPurify
6. **Fix postMessage wildcard origins** — specify expected origins
7. **Add input validation** server-side on all worker endpoints
8. **Remove dev credentials** from production-distributed `forge-auth.js`
9. **Expand `.gitignore`** to cover common sensitive file patterns

### Phase 3: Medium-Term (1–2 Months)

10. **Add a test framework** and write tests for core utilities
11. **Add a build pipeline** with minification
12. **Consolidate CSS variables** into a single source of truth
13. **Add CSP documentation** for consuming applications
14. **Implement client-side rate limiting** on API calls

### Phase 4: Ongoing

15. **Add ESLint** for code quality enforcement
16. **Set up CI/CD** with automated testing
17. **Add error tracking** (Sentry or similar)
18. **Consider migrating to TypeScript** for type safety
