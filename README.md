<p align="center"><img src="icon.png" width="120" alt="repo icon"></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="bronx-to-180 banner" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://cop1ouss.github.io/bronx-to-180/"><img alt="Open the app" src="https://img.shields.io/badge/%E2%96%B6%20open%20the%20app-live%20on%20GitHub%20Pages-a6e3a1?style=for-the-badge&labelColor=1e1e2e"></a>
</p>
<p align="center">
  <a href="https://github.com/Cop1ouss/bronx-to-180/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Cop1ouss/bronx-to-180/ci.yml?style=flat-square&label=CI&labelColor=1e1e2e&color=a6e3a1"></a>
  <a href="https://github.com/Cop1ouss/bronx-to-180/actions/workflows/codeql.yml"><img alt="CodeQL" src="https://img.shields.io/github/actions/workflow/status/Cop1ouss/bronx-to-180/codeql.yml?style=flat-square&label=CodeQL&labelColor=1e1e2e&color=89b4fa"></a>
  <a href="SECURITY.md"><img alt="Security policy" src="https://img.shields.io/badge/security-policy-f38ba8?style=flat-square&labelColor=1e1e2e"></a>
  <img alt="React: 19" src="https://img.shields.io/badge/React-19-89dceb?style=flat-square&labelColor=1e1e2e">
  <img alt="Vite: build" src="https://img.shields.io/badge/Vite-build-cba6f7?style=flat-square&labelColor=1e1e2e">
  <img alt="data: local only" src="https://img.shields.io/badge/data-local%20only-a6e3a1?style=flat-square&labelColor=1e1e2e">
  <img alt="mobile: first" src="https://img.shields.io/badge/mobile-first-a6e3a1?style=flat-square&labelColor=1e1e2e">
</p>

<p align="center">
  <a href="https://cop1ouss.github.io/bronx-to-180/"><img alt="bronx-to-180 on desktop" src="assets/screenshot-desktop.png" width="72%"></a>
  <a href="https://cop1ouss.github.io/bronx-to-180/"><img alt="bronx-to-180 on a phone" src="assets/screenshot-phone.png" width="22%"></a>
</p>

A personal, mobile-first fitness tracker for one goal: get from **228.6 lbs → 180 lbs** by **November 21, 2026**.

Track your weight, log workouts, and check off daily habits — all stored locally in your browser. No backend, no accounts, no API.

## Features

- **Home** — current weight, animated progress bar, lost/remaining/week stats, milestone tracker, recent workouts, and an "on track" badge.
- **Log** — record workouts (type, duration, notes), browse full history, delete entries.
- **Weight** — log weigh-ins, see day-over-day change, and a Recharts line chart of actual weight vs. target pace.
- **Habits** — 5 daily habit toggles with a score badge and a last-7-days bar chart.

All data persists in `localStorage` under the keys `b180_workouts`, `b180_weights`, and `b180_habits`.

## Tech Stack

- [React 19](https://react.dev/) + [Vite](https://vite.dev/)
- [React Router](https://reactrouter.com/) (HashRouter, for clean GitHub Pages routing)
- [Recharts](https://recharts.org/) for charts
- [lucide-react](https://lucide.dev/) for icons
- Plain CSS (dark theme, mobile-first, max-width 430px)

## Run Locally

```bash
npm install
npm run dev
```

Then open the printed local URL (typically http://localhost:5173/bronx-to-180/).

## Deploy to GitHub Pages

1. In `package.json`, replace `YOUR_GITHUB_USERNAME` in the `homepage` field with your GitHub username.
2. Make sure the repository is named `bronx-to-180` (matches `base` in `vite.config.js`).
3. Run:

```bash
npm run deploy
```

This builds the app and publishes the `dist/` folder to the `gh-pages` branch. Your app will be live at `https://YOUR_GITHUB_USERNAME.github.io/bronx-to-180/`.

## Customizing

Your goal, dates, habits, workout types, and milestones all live in [`src/utils/constants.js`](src/utils/constants.js). Seed data lives in [`src/utils/defaults.js`](src/utils/defaults.js).


## Project docs

| | |
| --- | --- |
| 📋 [PRD](docs/PRD.md) | The problem, the goal, scope and the finish line |
| 🛡️ [Security policy](SECURITY.md) | How to report a vulnerability privately |
| ⚖️ [License](LICENSE) | MIT |
| 🧪 [CI](.github/workflows/ci.yml) | What runs on every pull request |

---

<p align="center"><sub>Built by <a href="https://github.com/Cop1ouss">Dajoni Gomez</a> · part of the <a href="https://cop1ouss.github.io/Cop1ouss/">Uncook</a> journey log</sub></p>
