# 🎰 JJ Slot

A single-player, browser-only slot machine for personal entertainment. No real money, no accounts, no networking — all state lives in your browser's localStorage.

## Files

- `index.html` — redirects to the game
- `slot.html` — the main game (5×3 reels, 25 paylines, Wild / Scatter / Free Spins / Jackpot / Full Screen)
- `admin.html` — password-protected admin panel for adjusting credits, jackpot, viewing history

## Play

Open `slot.html` (or just `index.html`) in any modern browser. Works on mobile too.

## Admin

Open `admin.html`. Default password: `jj1234` (change inside the admin panel after first login).

## Deploy

Drag the entire folder to [Netlify Drop](https://app.netlify.com/drop) or any static host.

## Tech

Plain HTML / CSS / JS. Zero dependencies. Symbols are inline SVG.
