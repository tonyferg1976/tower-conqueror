# tower-conqueror

**Hollow Spire** — a single-file browser roguelike card game. Climb a three-floor tower (15 levels per floor), choosing your own path through battles, elites, mysteries, campfires and shops, and fight with a deck of attack, defense and boost cards.

## Play

Open `index.html` in any modern browser. No build step or dependencies (fonts load from Google Fonts).

## How it works

- **Floors:** Floor 1 The Lower Spire (boss: the Spire Warden), Floor 2 The Frostbound Vaults (boss: the Hoarfrost Wyrm), Floor 3 The Astral Crown (boss: the Hollow King). Each floor has its own areas, enemies and map.
- **Map:** branching paths up each floor; you can only climb upward. A campfire row and a miniboss guard level 8, and a campfire sits before the boss.
- **Coins:** you start with none. Each enemy killed drops 1 coin (elites 3, minibosses 6, bosses 10) and every won battle pays 1 more. Minibosses and elites also guarantee a relic.
- **Bridges:** special links on each map. Green Wayfinder Bridges let your next move go to any room on the level above; blue Skybridges jump up two levels; gold Treasure Bridges hold 2 coins; red Crumbling Bridges cost 4 HP but upgrade a random card.
- **Treasure Rooms:** 1–2 per floor behind padlocked paths. The padlock shows how many elites you must slay on that floor (1 below the miniboss, 2 above it). Inside: 4 coins and a choice of 3 relics.
- **Catch your breath:** after every miniboss and boss you heal to full, or gain +3 max HP if you were already at full health.
- **The Crossroads Witch:** 3–4 purple dotted paths on each floor's map summon her. She offers three of 13 double-edged relics (for example +3 damage on attack cards but −2 Block on defense cards, or +1 card drawn but −1 attack damage). Take one or refuse.
- **Enemy abilities:** mimics copy your cards at reduced power, and other enemies steal coins, drain health, shatter Block, slow you (fewer plays next turn), summon allies, split, explode, rewind damage or shuffle Burn cards into your deck.
- **Battles:** draw 5 cards a turn but only play a limited number (3 to start). Relics like the Tempo Gauntlet and Crown of Haste raise the limit. Fight up to three enemies at once; click one to target it.
- **Rooms:** Elites drop relics, Mysteries hold events and tests (riddles, a rune memory trial), Campfires heal or upgrade, Shops sell cards, relics and card removal.
- **Art:** hand-built pixel art. Every character is drawn pixel by pixel with crisp outlines, and battles take place in a pixel scene for each zone, with the fighters standing on the floor.
- **Relics:** every relic has its own icon on the relic shelf at the top right; hover or tap one to see what it does.
- **Difficulty:** Standard or Brutal (enemies +20% HP, +1 damage).
- **Sound:** music is generated live in the browser: an exploration theme that changes key in each zone, plus separate battle, elite and boss themes and sound effects. Use the Sound button to turn music or effects on or off and set the volume (remembered between visits).
- **Keys:** 1–9 play cards, E ends the turn, M toggles music.

Progress is saved in the browser at the map screen.
