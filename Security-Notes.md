# 🔐 Security Notes

How the site protects its visitors — and what it deliberately does **not** promise.

## 1. Strict Content Security Policy

Every page ships a meta CSP:

```
default-src 'self'; script-src 'self'; style-src 'self';
img-src 'self' data:; font-src 'self'; connect-src 'self';
object-src 'none'; base-uri 'self'; form-action 'self'; frame-src 'none'
```

Consequences:

- **Zero third-party requests** — no CDN, no analytics, no ads, no trackers, no web fonts from Google/Font Awesome servers. Fonts and icons are self-hosted files in `assets/fonts/` and `assets/vendor/`.
- No `<object>`/`<embed>`, no framing, no inline scripts, no `eval()`.
- Supply-chain risk is minimized: the page cannot silently pull in someone else's JavaScript even if a CDN would be compromised.

## 2. XSS-safe rendering

- **All dynamic content is inserted with `textContent`** — never `innerHTML` from data. A malicious string in a search box, a topic title or a quiz answer can never become executable markup.
- **Colours from data go through CSS custom properties** (`style.setProperty('--tint', …)`), not through style strings.
- **No inline event handlers** and no inline `style=""` attributes anywhere (the CSP would block them anyway).
- Search input is only *read* for scoring — it is never rendered as HTML.

## 3. Data & privacy

- The site is 100% static and client-side: **no backend, no form submissions** (`form-action 'self'`), nothing to intercept.
- The only data stored is `localStorage`: language (`cah.lang`), theme (`cah.theme`) and quiz best scores (`cah.best`). It never leaves the browser.
- No cookies, no fingerprinting, no logging — there is no server to log anything.

## 4. Honest content policy

- The stat strip shows only the site's real counts (8 / 30 / 24 / 3). There are **no invented statistics**.
- The one external figure used — *MFA blocks over 99% of automated account-compromise attacks* — is attributed to **Microsoft** in the text itself and matches Microsoft's public statements.
- The FAQ and search banks are preserved from the original Cyber Awareness Hub project; lesson copy was simplified into plain English without changing the facts.

## 5. What the site cannot do (scope)

- It is **awareness material, not incident response**: for a real incident, follow your institution's official security guidance (documented in the site footer too).
- `https://` on GitHub Pages and browser-validated content are platform features — the site itself holds no secrets and requests no privileged permissions.
