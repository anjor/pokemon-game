# Gotta Catch 'Em! ⚡

A simple Pokemon game for young kids (built for ages 5 and 9) — one
self-contained HTML file, no install, no build step.

**Play it:** open `index.html` in a browser, or visit the GitHub Pages site.

## What's in the game

- **Two trainer profiles** — each kid picks an avatar buddy, types their name,
  and gets their own collection (saved in the browser's localStorage).
- **Catch** 🌿 — click rustling grass, throw a Pokeball, build your collection.
  Rare Pokemon (Charizard, Mew, Snorlax...) appear occasionally.
- **Battle** ⚔️ — turn-based battles with typed moves, kid-favored difficulty,
  and no penalties for losing. The wild Pokemon shows up first, so you can
  pick a type that beats it: water beats fire for a **super effective** hit.
  There is no "not very effective" penalty, so no matchup is harder than a
  plain battle. Random tapping loses about 1 battle in 5. Win twice with a Pokemon to evolve it, one
  stage at a time (Dratini → Dragonair → Dragonite). Once per battle you can
  **Terastallize** 💎: your Pokemon turns to shining crystal in its type color,
  wears a gem crown, and gets boosted moves. Pokemon with a Mega form can also
  **Mega Evolve** ⚡ mid-battle for an extra power boost.
  Charizard can pick Mega Charizard X or Mega Charizard Y.
- **Match** 🎴 — memory pairs using the Pokemon you've caught, in small (easy)
  or big grids.
- **Pokedex** 📕 — every Pokemon in the game, with a count of how many you've
  found. Ones you haven't found yet are dark silhouettes. A Pokemon stays in
  your Pokedex after it evolves. Duplicate badges show extras. Tap a Pokemon for its type, a fun fact, its real size, and its evolution chain. Some
  favorites have special-form chips — tap to watch them **Mega Evolve** ⚡,
  **Gigantamax** 🔴, or show off an **Alolan/Galarian** regional form 🗺️.

Designed so a 4-year-old can navigate alone: big picture buttons, minimal
reading, and a reset that requires holding a button for 3 seconds behind a
very loud warning screen.

## Notes

- Pokemon artwork loads at runtime from the
  [PokeAPI sprites](https://github.com/PokeAPI/sprites) CDN, so the game needs
  an internet connection while playing.
- Pokemon is © Nintendo / Creatures Inc. / GAME FREAK inc. This is a
  non-commercial fan project; the code is MIT-licensed (see LICENSE), the
  artwork is not.
