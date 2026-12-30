<div align="center">

# ⌨️ Myanmar Typing

**မြန်မာ ယူနီကုဒ် စာရိုက်လေ့ကျင့်ရေး** — learn, practice, and track your Myanmar Unicode typing in the browser.

A typing tutor maintained by **[MyanmarDeveloperSpace](https://github.com/MyanmarDeveloperSpace)**.

🌐 **Live:** https://myanmartypings.vercel.app/  
🐙 **Organization:** https://github.com/MyanmarDeveloperSpace  
📦 **Repository:** https://github.com/MyanmarDeveloperSpace/MyanmarTyping

[Features](#features) · [Getting Started](#getting-started) · [How to Use](#how-to-use) · [PWA](#install-as-an-app-pwa) · [Feedback](#feedback-and-permission-requests) · [License](#credits--license)

</div>

---

## About

Myanmar Typing helps learners build accurate Myanmar Unicode typing habits using a regular English-layout keyboard — no special Myanmar keyboard installation required. Lessons, real dictionary words, on-screen key hints, and local progress tracking make it useful for both first-time learners and people improving their speed.

The project is owned and maintained by **MyanmarDeveloperSpace**, a Myanmar-based developer organization. Learners are welcome to use the hosted app and share feedback. Copying or cloning the repository is not permitted; see [LICENSE](LICENSE) for details.

## ✨ Features

- **📚 Guided Lessons** — Structured learning path across **Basic, Intermediate, Advanced, and Professional**, plus extra practice modes (random exercises, category/lesson selection, and consonant-group drills).
- **📝 Myanmar Word Practice** — Type real dictionary words grouped by part of speech: nouns, verbs, adjectives, adverbs, pronouns, conjunctions, particles, and postpositions.
- **🌧️ Two Word Games** — **Game I** uses lesson words with three speed levels; **Game II** uses the Myanmar word collection with four part-of-speech levels and saved best scores.
- **⌨️ English → Myanmar Key Mapping** — Physical English keys are mapped to Myanmar Unicode characters automatically.
- **🎯 Real-time Feedback** — Correct/wrong highlighting, current-character cursor, and an on-screen keyboard with next-key and Shift hints.
- **📊 Accuracy & Speed Tracking** — CPM and accuracy percentage saved per session in `localStorage`.
- **🌗 Day / Night Mode** — Light and dark themes, remembered across visits.
- **⛶ Full Screen** — Distraction-free practice from the navbar.
- **📲 PWA Support** — Installable on desktop and mobile, with offline support in production builds.
- **💾 Local-first Progress** — No account or backend required; lesson progress and statistics stay in your browser.

## 🧰 Tech Stack

- [Next.js](https://nextjs.org/) 16 (App Router) + [React](https://react.dev/) 19
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/) 4
- Service worker / Web App Manifest (PWA) + `localStorage` for persistence

## ✅ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) **20.9+** (LTS recommended)
- npm

### Setup

> **Note:** This repository is proprietary — cloning, copying, or redistributing the source is not allowed without prior written permission from MyanmarDeveloperSpace. See [LICENSE](LICENSE). To use the app, open the [live site](https://myanmartypings.vercel.app/).

With written permission and an authorized local copy of the project:

```bash
cd MyanmarTyping
npm install
```

## ▶️ Run

### Development

```bash
npm run dev
```

Open **http://localhost:3000**.

> The service worker is disabled/unregistered in development so a cached old HTML document cannot cause React hydration errors. Hot reload shows code changes immediately.

### Production

```bash
npm run build
npm start
```

Open **http://localhost:3000**.

> PWA offline and install support is enabled in the production build.

### Other scripts

```bash
npm run lint             # ESLint
npm run generate:words   # regenerate word data from myanmar-word/json-files
```

## 🕹️ How to Use

1. Open the app at the live site or on localhost.
2. Choose a mode from the home screen:
   - **Take Lesson** — continue structured lessons (Basic → Intermediate → Advanced → Professional).
   - **Practice I / II / III** — random exercises, category lessons, or consonant-group practice.
   - **Myanmar Words** — type real words grouped by part of speech.
   - **Game I / Game II** — falling-word typing games with saved best scores.
   - **Statistics** — review saved accuracy and CPM results.
   - **Settings / About** — adjust typing options or read about the project.
3. Click the typing area and start typing on your **English keyboard**; the app converts keys to Myanmar Unicode automatically.
4. Follow the on-screen keyboard: **burnt tangerine = next key**, **blue = Shift key**.
5. Completed lines advance automatically, and progress/statistics are saved locally.

### Settings

- **Prevent typing past errors** — blocks advancing until the correct key is typed.
- **Disable current character highlight** — hides the cursor highlight.
- **Hide on-screen keyboard** — hides the keyboard helper.
- **Reset progress / statistics** — clears locally saved data.

## 📲 Install as an App (PWA)

1. Open the deployed HTTPS site, or run the production build (`npm run build && npm start`).
2. Click **Install App** on the home screen (or use your browser's install menu).
3. Launch it as a standalone app.

> PWA installation works best on **HTTPS** or **localhost**. The service worker is intentionally disabled in `npm run dev`.

## 🎨 Design

The interface follows the editorial **Diagram Design** system: paper/ink surfaces, hairline rules, small radii, no shadows, one burnt-tangerine accent, and an Instrument Serif + Geist + Geist Mono type split. See [DESIGN.md](DESIGN.md) for the token table and component rules.

## 📁 Project Structure

```text
.
├── public/                 # fonts, icons, service worker, static assets
├── scripts/                # word-data generator for the Myanmar word modes
├── src/
│   ├── app/                # routes (/, /lesson, /practice*, /words, /game*, /stats)
│   ├── components/         # typing UI, word games, keyboard, theme toggle, PWA
│   ├── data/               # lesson content + generated Myanmar word data
│   └── lib/                # keyboard mapping, lessons, word data, storage
├── myanmar-word/           # MyanmarWords research data (source for word modes)
├── godot-original/         # original Godot project (reference)
├── DESIGN.md
├── LICENSE
├── package.json
└── README.md
```

## 🤝 Feedback and Permission Requests

- **Issues** — report bugs, inaccurate lessons or words, and propose features: https://github.com/MyanmarDeveloperSpace/MyanmarTyping/issues
- **Discussions** — ask questions and share ideas: https://github.com/MyanmarDeveloperSpace/discussions

Copying, cloning, forking, or redistributing this repository is **not allowed** without prior written permission from MyanmarDeveloperSpace. Code contributions and reuse requests must be approved in writing through the organization's GitHub profile: https://github.com/MyanmarDeveloperSpace.

## 🌱 Community

- **Organization:** https://github.com/MyanmarDeveloperSpace
- **Repository:** https://github.com/MyanmarDeveloperSpace/MyanmarTyping
- **Bug reports & feature requests:** https://github.com/MyanmarDeveloperSpace/MyanmarTyping/issues
- **Pull requests:** https://github.com/MyanmarDeveloperSpace/MyanmarTyping/pulls
- **Discussions:** https://github.com/MyanmarDeveloperSpace/discussions
- **Live app:** https://myanmartypings.vercel.app/

## 📄 Credits & License

- **Application code and original content:** © 2026 [MyanmarDeveloperSpace](https://github.com/MyanmarDeveloperSpace). All rights reserved. Licensed under the [Proprietary License](LICENSE) — **copying, cloning, forking, redistribution, and derivative works are not permitted** without prior written permission from the organization. This project is not open source.
- Myanmar word data and reference material: `myanmar-word/` (see `myanmar-word/LICENSE`).
- Bundled fonts and third-party assets: `public/fonts/` and `godot-original/Assets/` (see the adjacent `.license` files).
- UI design system derived from the Diagram Design skill (MIT); see [DESIGN.md](DESIGN.md).
- Original Godot reference implementation preserved in `godot-original/`.
