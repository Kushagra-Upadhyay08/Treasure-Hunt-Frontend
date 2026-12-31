# Red Hat Day 2026 — Treasure Hunt Frontend

Standalone, responsive HTML frontend pages for the **CHARUSAT Red Hat Day 2026 Treasure Hunt** (desktop Admin portal + mobile-first Player app).

## Entry Flow

1. **Landing Page** — [`index.html`](index.html) / [`landing-page-final.html`](landing-page-final.html)
   - Header keeps **Red Hat · Treasure Hunt** and **Leaderboard** (`leaderboard-final.html`).
   - Mobile-optimized for `360px+` phones and desktop screens.
   - **Sign in with Team Pass** opens [`login-page-final.html`](login-page-final.html).
2. **Login Page** — [`login-page-final.html`](login-page-final.html)
   - Wrong credentials trigger a live 2.5D rigged cartoon Tux shaking his head **NO**.
   - Valid credentials merge into a key, slide into the red treasure box's black keyhole, open the chest, and flood the screen with light before redirecting.
3. **Demo Credentials**
   - **Admin:** `admin` / `1234` → opens [`Admin page.html`](Admin%20page.html)
   - **User:** `user` / `1234` → opens [`team-app.html`](team-app.html) (player Hunt view)
   - Inside `team-app.html`, real Team IDs (`RH-2026-0001`–`RH-2026-0057`) + 4-digit PIN are also supported.

## Included Pages

| Page | Purpose |
| --- | --- |
| `index.html` / `landing-page-final.html` | Public event landing page (desktop + mobile) |
| `login-page-final.html` | Creative Tux & red treasure box login |
| `team-app.html` | Mobile player app (`Hunt`, `Ranks`, `Help`, 3D envelope clue reveal, offline `jsQR` scanner) |
| `Admin page.html` | Combined Admin portal (6 Control Panel tabs, `Leaderboard`, `Admin ▾ → Volunteer`, Light/Dark arch theme toggle) |
| `leaderboard-final.html` | Live standings with podium & checkpoint drill-down |
| `live-ops-final.html` | Offline real CHARUSAT OpenStreetMap 3D SVG stuck-team heatmap & broadcast |
| `teams-excel-final.html` | Teams Hub with 3D flip deck, QR zoom & offline SheetJS |
| `path-matrix-final.html` | Route matrix with 3D opening book previews |
| `locations-riddles-final.html` | Locations & riddles manager |
| `qr-question-manager-final.html` | Combined QR designer & question bank |
| `traps-final.html` | Trap QRs, meme vault & scan stats |
| `volunteer-control-final.html` | Volunteer checkpoint assignments, directory & volunteer broadcast |
| `admin-header-footer-final.html` | Shared admin header/footer template |

## Running Locally

Open `index.html` directly in a modern browser, or serve this folder with any static server:

```sh
npx serve .
```

> **Note:** Volunteer contact entries in `volunteer-control-final.html` and broadcast history use sample/preview client-side data stored in `localStorage`.
