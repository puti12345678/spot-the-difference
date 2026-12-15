# Spot the Difference — 5 Levels

An original browser spot-the-difference game built for the make.fun contest
"Make the best spot the difference game".

## How to play
Open `index.html` in any modern browser — no build step, no dependencies,
no external assets. All artwork is original and drawn in code (inline SVG).

- 5 levels: Sunny Park, Beach Day, City Night, On the Farm, Space Trip
- Exactly 7 differences in each level
- Click a difference on either picture; found differences are marked on both
- Wrong clicks cost points; each level has 2 hints
- Timer, score, level progress, star-rated level results, win screen, restart
- Responsive: works on phone and desktop

## Tech
Single static `index.html` (HTML + CSS + vanilla JavaScript).
Deterministic artwork, so the only differences between the two pictures are
the 7 intended ones per level.
