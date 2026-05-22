# huguette's Campus Chase

A simple school-themed Pac‑Man clone built with **Vue 3** + **Tailwind CSS**.

## Theme Mapping

- Pac‑Man → Student (🧑‍🎓)
- Ghosts → Prefects/teachers (🧑‍🏫)
- Maze walls → School blocks / maize field
- Dots → Books
- Power pellets → “Free period” (hide power)
- Game over → Prefect catches student

## Features

- Maze rendered with a Tailwind-styled CSS grid
- Continuous movement + direction buffering (classic Pac‑Man feel)
- Prefects chase the student (simple Manhattan logic + randomness so they don’t get stuck)
- Hide power: prefects become vulnerable (😰) for a few seconds
- Tunnel wrap: move off one side and appear on the other (on the tunnel row)
- Progression: **L3 → L4 → L5**, each with **Term 1 → Term 2 → Term 3**
- Timer + best record (shortest total time) saved in `localStorage`

## Run the App

### Prerequisites

- Node.js 18+ (recommended)

### Install dependencies

```bash
npm install
```

### Start dev server

```bash
npm run dev
```

Open the URL printed in the terminal (usually `http://localhost:5173`).

### Build for production

```bash
npm run build
```

### Preview production build

```bash
npm run preview
```

## How to Play

- Desktop: use **Arrow Keys**
- Mobile: use the on-screen **D‑pad**
- Collect all **books** to clear the term
- Grab a **free period** (cyan) to temporarily hide and reset prefects on contact

## Code Location

- `src/App.vue` – all game logic + UI
- `src/style.css` – Tailwind import + background styling

