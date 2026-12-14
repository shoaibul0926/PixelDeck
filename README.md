<h1 align="center">🕹️ PixelDeck</h1>
<p align="center">A retro arcade hub aggregating 16 independently-built, independently-deployed browser games behind one front end.</p>

<p align="center">
  <a href="https://shoaibul0926.github.io/PixelDeck/"><img src="https://img.shields.io/badge/Play-PixelDeck-FF5252?style=flat-square&logo=itchdotio&logoColor=white" alt="PixelDeck live"></a>
  <a href="https://github.com/shoaibul0926/PixelDeck/releases/download/latest/PixelDeck.apk"><img src="https://img.shields.io/badge/Download-Android%20APK-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android APK"></a>
  <img src="https://img.shields.io/badge/Games-16-6E56CF?style=flat-square">
  <img src="https://img.shields.io/badge/Status-Public-2ea44f?style=flat-square">
</p>

---

### 🚀 Features

- 🕹️ 16 playable games — snake, Sudoku, a Mario-style platformer, a space shooter, a car racer, and more — each its own standalone repo, launched live from one hub
- 📱 Android app: the same site wrapped with Capacitor; a GitHub Actions workflow (`build-apk.yml`) builds the APK and publishes it to a GitHub Release on every push
- 🧩 Single-source game registry (`js/games.js`): one entry per game (slug, title, description, icon/thumb, live URL, accent color) — adding a new game touches nothing else in the codebase
- 🖥️ Retro CRT-styled UI across the hub (`index.html`, `js/hub.js`) and the game-launch screen (`play.html`, `js/play.js`): animated splash, scanline effects, per-game accent glow

### 🏗️ How it works

```
PixelDeck/
├── js/
│   ├── games.js    the registry — single source of truth for every game card
│   ├── hub.js       renders the hub grid from the registry
│   └── play.js       play.html?g=<slug> reads the registry and launches that game's live URL
├── index.html        hub / splash screen
├── play.html          per-game launch screen
├── css/                retro CRT styling
└── scripts/            build-www.js — assembles the Capacitor www/ bundle for Android
```

Each game is its own independently-deployed GitHub Pages site; PixelDeck itself holds no game logic, only the registry and the launch chrome around it.

```
HTML5 · Vanilla JS · Capacitor · GitHub Actions · GitHub Pages
```

### 🎮 All 16 games

<details>
<summary><b>See the full list</b></summary>
<br>

Each game links to its **live, playable build**.

| Game | Game | Game |
|---|---|---|
| [▶ Basketball Shooter](https://shoaibul0926.github.io/My-first-game/) | [▶ Space Shooter](https://shoaibul0926.github.io/space-shooter-game/) | [▶ Mario-Style Platformer](https://shoaibul0926.github.io/new-mario-game/) |
| [▶ Car Racing](https://shoaibul0926.github.io/car-racing-game/) | [▶ Flappy Bird Clone](https://shoaibul0926.github.io/flappybird-game/) | [▶ Snake](https://shoaibul0926.github.io/snake-game/) |
| [▶ Sudoku](https://shoaibul0926.github.io/Sudoku-game/) | [▶ Brick Breaker](https://shoaibul0926.github.io/brick-breaker-game/) | [▶ Fruit Slice](https://shoaibul0926.github.io/fruit-slice-game/) |
| [▶ Bubble Pop](https://shoaibul0926.github.io/bubble-pop-game/) | [▶ Bird Hunt](https://shoaibul0926.github.io/bird-hunt-game/) | [▶ Whack-A-Mole](https://shoaibul0926.github.io/whack-a-mole-game/) |
| [▶ Block Stacker](https://shoaibul0926.github.io/block-stacker-game/) | [▶ Number Merge](https://shoaibul0926.github.io/number-merge-game/) | [▶ Simon Sequence](https://shoaibul0926.github.io/simon-sequence-game/) |
| [▶ Road Crosser](https://shoaibul0926.github.io/road-crosser-game/) | | |

</details>

### 🖥️ Run it locally

```bash
npm install
npm run build:web      # assemble the Capacitor www/ bundle
npm run android:sync   # sync into the Android project
```

For the web hub itself, just open `index.html` — it has no build step.
