# Nora's Game Room

A kid-friendly web project with three interactive learning games:

- Math Quest (Grade 2-3)
- Typing Trail (Grade 2)
- Spelling Star (Grade 2)

## Project Structure

- `index.html` - Home page with game cards
- `home.css` - Home page styling
- `math-game.html` + `script.js` + `styles.css` - Math game
- `typing-game.html` + `typing-script.js` + `typing-styles.css` - Typing game
- `spelling-game.html` + `spelling-script.js` + `spelling-styles.css` - Spelling game
- `assets/` - Images used by the UI

## Run Locally

This is a static site. Open `index.html` directly in a browser, or use a local server:

```bash
cd /Users/ttan/Documents/Practicum/mar-13-2026
python3 -m http.server 8000
```

Then visit:

- <http://localhost:8000>

## Notes

- Games include visual animations, sound effects, and balloon-based break logic.
- No external build step is required.
