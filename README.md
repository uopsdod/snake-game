# Snake Game

A one-page browser snake game served from a local HTTP server.

## Run

Pick whichever you have installed:

### Python (no install needed on macOS)

```bash
python3 -m http.server 8000
```

### Node.js

```bash
npx serve -l 8000 .
```

Then open <http://localhost:8000> in your browser.

## Controls

- **Arrow keys** or **WASD** — move
- **Space** — pause / resume
- **Play Again** button — restart after game over

## Files

- `index.html` — the entire game (HTML + CSS + JS in one file)
- `README.md` — this file

Best score is stored in `localStorage`, so it persists between sessions on the same browser.
