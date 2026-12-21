# Wordcraft

A pass-and-play crossword tile game for 2–4 players on one phone or laptop.

- Open `index.html` through any web server (it loads `words.txt`), e.g. `python3 -m http.server`, or enable GitHub Pages.
- Tap a tile, then a square (or drag it). On a laptop, click a square and type.
- The score preview shows before you play, and invalid words are flagged.
- Standard 100-tile set and letter values, 50-point bonus for using all 7 tiles, draw-for-first, swaps only with 7+ tiles in the bag, game ends after six scoreless turns.
- Optional challenge mode instead of automatic word checking.
- Shake your phone to shuffle (needs the page served from its own site, e.g. GitHub Pages).
- Title music, plus a saved score history with wins and best scores.
- A "pass it on" screen hides each player's tiles between turns.
- Games save automatically in the browser; reopening offers Continue or New game.

Word list: ENABLE (public domain), 172,000+ words.

## Spin & Solve

A second pass-and-play game lives in `spin/`: spin a prize wheel, call letters, buy vowels and solve hidden phrases. 2–4 players, 3–5 rounds, 456 puzzles across 17 categories, shake to spin, saved games and score history. On GitHub Pages it's at `/Wordcraft-Game/spin/`.
