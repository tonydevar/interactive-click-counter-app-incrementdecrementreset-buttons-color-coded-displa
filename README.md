# Click Counter

An interactive click counter app. Single self-contained HTML file — no dependencies, no build step.

## Usage

Open `index.html` directly in any web browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Or double-click the file in your file manager
```

## Features

- **Increment / Decrement / Reset** buttons
- **Color-coded display:** green (positive), red (negative), gray (zero) — with smooth color transitions
- **History log:** last 10 actions with timestamps, newest first
- **Keyboard shortcuts:** `+` to increment, `−` to decrement, `R` to reset
- Mobile-responsive (works at 320px and up)
- Dark mode support via `prefers-color-scheme`
- Respects `prefers-reduced-motion`
- Zero external dependencies — pure HTML, CSS, vanilla JS

## Deploy

Drop `index.html` onto any static host (GitHub Pages, Netlify, Vercel, etc.).
