# ✏️ Editing Content (Contributor Guide)

Everything on the site can be changed with a plain text editor — there is **no build step** and no framework. This page explains where each kind of text lives.

## Run it locally first

```bash
cd Cyber-Awareness-Hub-Exito
python3 -m http.server 8000
# open http://localhost:8000
```

Opening the files directly (`file://`) also mostly works, but a local server matches the real CSP behaviour best.

---

## Where things live

```
assets/js/data-ui.js       all interface strings (nav, buttons, headings, hints)
assets/js/data-content.js  lessons: TOPICS + HABITS + FAQ30 + SEARCH_TOPICS + QUIZ
assets/js/i18n.js          language engine + shared translations logic
assets/js/ui.js            theme, nav drawer, ticker, reveals, counters, tilt
assets/js/home.js          globe, topic grid, search engine (home page)
assets/js/learn.js         topic sections, scenario checks, habits
assets/js/quiz.js          quiz flow + best-score storage
assets/js/faq.js           FAQ filters, search, accordion
assets/css/style.css       the whole design system (dark + light themes are CSS variables)
```

> All page scripts render text with `textContent`. **Please keep it that way** — never switch to `innerHTML` with data strings (XSS-safe rule, see [[Security-Notes]]).

## 1. Interface strings — `data-ui.js`

Three language objects (`en`, `si`, `ta`) hold every label. Example:

```js
nav_learn: "Learn",          // in en
nav_learn: "ඉගෙන ගන්න",       // in si
```

Placeholders: `{n}` `{t}` `{c}` are replaced by the code (e.g. question counter *"Question {n} of {t}"*). Always keep the placeholder in your translation.

Any string used by an HTML element has `data-i18n="key_name"` on it, and placeholders `data-i18n-placeholder="key"`. Adding a label = add the key to **all three** language objects.

## 2. Lessons — `TOPICS` in `data-content.js`

Each topic looks like:

```js
{
    id: "phishing", icon: "fa-envelope-open-text", color: "#f87171",
    t: { en: "…", si: "…", ta: "…" },        // title
    short: { en: "…", si: "…", ta: "…" },    // card blurb (home)
    intro: { en: "…", si: "…", ta: "…" },    // section intro
    signs:  [ {en:"…",si:"…",ta:"…"}, … ],   // warning-sign list
    steps:  [ {en:"…",si:"…",ta:"…"}, … ],   // defense list
    scen: { text: {en,si,ta}, isScam: true, explain: {en,si,ta} }
}
```

- `icon` — any Font Awesome free solid name already included (self-hosted subset).
- `color` — any hex; it tints the card, section border and badges automatically.
- `isScam: true/false` — the correct answer for the *Scam or Safe?* check.

## 3. FAQ — `FAQ30` and its categories — `faq.js`

Each entry: `{en:{q,a}, si:{q,a}, ta:{q,a}}`. Keep exactly 30 questions or update the stats string (`s2_l`).

The **filter chips** map through a table in `faq.js` (`FAQ_CATS`), one per question in the same order:

```
passwords, phishing, phishing, passwords, passwords, malware, …
```

If you add/reorder questions, update that table so filters keep the right counts.

## 4. Search bank — `SEARCH_TOPICS`

Fields: `category`, `icon`, `color`, `question`, `answer`, `keywords` (all localized objects; keywords are arrays of lowercase strings per language). Keywords score highest, so write the phrases a student would actually type.

## 5. Quiz — `QUIZ`

```js
{ cat: "phishing", q: {en,si,ta}, opts: {en:[…],si:[…],ta:[…]},
  ans: 0, why: {en,si,ta} }
```

- `ans` is the index (0-based) of the correct option inside each language list.
- Quiz categories are the five `cat` values: `phishing`, `passwords`, `social`, `malware`, `privacy` — **24 questions total**. The quiz picker counts them live from this data, so totals update automatically if you add or remove questions.
- Best scores are saved in `localStorage["cah.best"]` as `{catId:{c,t}}`.

## 6. Design tokens

Colours, spacing, fonts and glass effects are CSS variables at the top of `assets/css/style.css` (`:root` for dark, `[data-theme="light"]` for light). Change once, applies everywhere.

## Commit etiquette

- One logical change per commit, e.g. `Content: add "digital footprint" lesson scenario`.
- Test after every content change: the language switch must work in all three languages before you push.
