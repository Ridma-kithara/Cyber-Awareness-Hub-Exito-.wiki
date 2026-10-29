# 🧭 Site Guide

A walkthrough of every page of the **Cyber Awareness Hub — Exito** and what each interactive piece does. The site has no sign-up, no tracking and no ads — everything runs in your browser.

🌐 Live URL: <https://ridma-kithara.github.io/Cyber-Awareness-Hub-Exito-/>

---

## 🏠 Home — `index.html`

![Home page](home-dark.png)

- **3D network globe** — hand-built projection drawn on a `<canvas>`: 140 nodes on a sphere, perspective + depth fade, connections between nearby nodes. **Drag it** with mouse or finger — it spins with inertia and settles back to slow rotation.
- **Real-count stats** — the strip counts *the site's real content*: **8 core topics, 30 FAQ answers, 24 quiz questions, 3 languages**. No invented numbers.
- **Topic grid** — 8 cards (phishing, passwords, social engineering, malware, privacy, Wi-Fi/network, scams, awareness). Each links deep into the Threat Library.
- **Question search** — type *“what is phishing”*, *“MFA”*, *“public wifi”*… The engine scores keywords, category names, questions and answers, and always shows the top 5 with the full explanation. No results? You get 4 suggestion chips — click one to auto-fill.
- **Awareness ticker** — scrolling evergreen safety tips; pauses when you hover it.

## 📖 Learn — `learn.html` (Threat Library)

![Threat Library](learn-dark.png)

- **Sticky sidebar** — 8 topic chips; click to smooth-scroll; the active one highlights.
- **Each topic section contains:**
  - an *intro* in plain language;
  - ⚠️ **Warning signs** — how to recognize the trick;
  - ✅ **Defenses** — what to do about it;
  - 🎭 **“Scam or Safe?”** — a real-style message you judge yourself, with instant feedback and an explanation either way.
- **Defensive habits band** — the 3 habits that stop most everyday attacks (MFA, auto-updates, backups) with the reasoning behind each.

## ⚡ Quiz — `quiz.html`

- **Pick a topic** — phishing, passwords, social, malware, privacy — or a **mixed** run of everything.
- **10 random questions**, no timer. Every answer gives a correct/incorrect flag **plus the explanation** (“Why”).
- **Result screen** — animated score ring (percentage), a graded message, and a **review list** showing your answer (and the right one when you missed).
- **Best score per category** is stored in `localStorage` (`cah.best`) — on your device only, nothing is uploaded.

## ❓ FAQ — `faq.html`

- **30 essential questions** — from *“What is a password?”* to *“What is an insider threat?”* — with the complete bank preserved in all three languages.
- **Filter chips** — All / Passwords / Phishing / Social / Scams / Malware / Privacy / Network — the counter updates live (e.g. *“Showing 4 of 30 questions”*).
- **Language-aware search** and an **accordion** you can keep on multiple items at once.

---

### Small details worth knowing

- **`404.html`** is a friendly not-found page; GitHub Pages serves it automatically when a link misses.
- **Skip link** for keyboard users, visible focus outlines, and `aria-live` regions for search results and quiz feedback.
- **Reduced-motion**: if your OS asks for less motion, the globe and animations switch to calm/static variants.
