# BrainGym games hub

The home page of https://vinayakj009.github.io/: one icon per game. Hovering an icon (or focusing it with the keyboard) shows its description, and a click opens the game. On touch screens a tap opens a popup with the description and a Play button.

| Game | Address | Repo |
|---|---|---|
| ChaserRead | https://vinayakj009.github.io/chaser-read/ | `Vinayakj009/chaser-read` |
| Wink Blaster | https://vinayakj009.github.io/WinkBlaster/ | `Vinayakj009/WinkBlaster` (built from `web/` into `docs/` with `npm run build`) |
| NumberCrunch | https://vinayakj009.github.io/number-crunch/ | `Vinayakj009/number-crunch` |
| TurnSmith | https://vinayakj009.github.io/turn-smith/ | `Vinayakj009/turn-smith` |
| Spelling Bee | https://vinayakj009.github.io/spelling-bee/ | `Vinayakj009/spelling-bee` |

## How it fits together

- Every game has its own repo, GitHub Pages site (`main` `/docs`), manifest, icons, service worker (scoped to its own folder) and saved data with its own key prefix. Games share no code.
- This hub is served by GitHub Pages from `main` `/docs`. It has **no service worker and no offline cache** on purpose, so it can never interfere with a game's cache. It only links to the games and shows their icons.

## Adding a game

Add one line to the `GAMES` list in `docs/index.html`:

```js
{ name: 'My Game', url: 'my-game/', icon: 'my-game/icons/icon-192.png', emoji: '🎯', about: 'One line about the game.' },
```

`PLAN.md` is the ChaserRead game plan (the live version is a Claude Doc).
