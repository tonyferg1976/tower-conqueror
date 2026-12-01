# tower-conqueror

**Hollow Spire** — a single-file browser roguelike card game. Climb a 15-floor tower, choosing your own path through battles, elites, mysteries, campfires and shops, and fight with a deck of attack, defense and boost cards.

## Play

Open `index.html` in any modern browser. No build step or dependencies (fonts load from Google Fonts).

## How it works

- **Map:** branching paths up the tower; you can only climb upward. The Spire Warden waits on floor 15.
- **Zones:** The Flooded Undercroft (1–4), The Ossuary Halls (5–9), The Ember Forges (10–14), The Broken Crown (boss).
- **Battles:** draw 5 cards a turn but only play a limited number (3 to start). Relics like the Tempo Gauntlet and Crown of Haste raise the limit. Fight up to three enemies at once; click one to target it.
- **Rooms:** Elites drop relics, Mysteries hold events and tests (riddles, a rune memory trial), Campfires heal or upgrade, Shops sell cards, relics and card removal.
- **Art:** hand-built pixel art. Every character is drawn pixel by pixel with crisp outlines, and battles take place in a pixel scene for each zone, with the fighters standing on the floor.
- **Relics:** every relic has its own icon on the relic shelf at the top right; hover or tap one to see what it does.
- **Difficulty:** Standard or Brutal (enemies +20% HP, +1 damage).
- **Sound:** music is generated live in the browser: an exploration theme that changes key in each zone, plus separate battle, elite and boss themes and sound effects. Use the Sound button to turn music or effects on or off and set the volume (remembered between visits).
- **Keys:** 1–9 play cards, E ends the turn, M toggles music.

Progress is saved in the browser at the map screen.
