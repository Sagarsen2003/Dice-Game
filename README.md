<div align="center">

<img src="./logo.png" alt="Dice Game Logo" width="88" />

# 🎲 Dice Game

**Two-Player Browser Dice Roller with Instant Page-Refresh Rolls, Dynamic DOM Image Updates, and Automated Winner Detection**

Built with vanilla **HTML5**, **CSS3**, and **JavaScript** — refresh the browser to roll two six-sided dice (`dice1.png`–`dice6.png`), compare both values immediately on load, and announce **Player 1**, **Player 2**, or a **Draw** in a clean retro UI.

### [Live Demo — Play Dice Game](https://sagarsen2003.github.io/Dice-Game/)

[![Live Site](https://img.shields.io/badge/LIVE_DEMO-Dice_Game-2E9E7B?style=for-the-badge&logo=githubpages&logoColor=white)](https://sagarsen2003.github.io/Dice-Game/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Developed by **[Sagar Sengupta](https://github.com/Sagarsen2003)**

</div>

---

## Demo

### Live Working Site & Gameplay Walkthrough

> **Live Website:** https://sagarsen2003.github.io/Dice-Game/  
> Live browser capture showing the initial static template (`Refresh Me` with default `dice6.png` faces) followed by consecutive page reloads (**F5 / Browser Refresh**) rolling `5 vs 2` (`🚩 Play 1 Wins!`), `2 vs 6` (`Player 2 Wins! 🚩`), `4 vs 4` (`Draw!`), `6 vs 1` (`🚩 Play 1 Wins!`), and `3 vs 5` (`Player 2 Wins! 🚩`).

<div align="center">
  <img src="./docs/demo/dice-demo.gif" alt="Dice Game Page-Refresh Gameplay Walkthrough Demo" width="100%" />
</div>

### Visual Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Initial Template (<code>Refresh Me</code>)</strong><br />
      <img src="./docs/screenshots/01-initial-state.png" alt="Default HTML state displaying Refresh Me heading and both dice at dice6.png" />
    </td>
    <td width="50%" align="center">
      <strong>Player 1 Wins</strong><br />
      <img src="./docs/screenshots/02-player1-wins.png" alt="Player 1 winning with 6 against Player 2 rolling 2" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Player 2 Wins</strong><br />
      <img src="./docs/screenshots/03-player2-wins.png" alt="Player 2 winning with 5 against Player 1 rolling 1" />
    </td>
    <td width="50%" align="center">
      <strong>Draw Outcome</strong><br />
      <img src="./docs/screenshots/04-draw-result.png" alt="Draw screen when both Player 1 and Player 2 roll 4" />
    </td>
  </tr>
</table>

---

## How It Works

The game executes completely client-side in the browser whenever the page loads or refreshes. The markup in [`index.html`](./index.html) defines the heading and two dice slots, [`styles.css`](./styles.css) handles the layout and typography, and [`index.js`](./index.js) generates both rolls and updates the DOM immediately at load time.

### Step-by-Step Working

1. **Initial Static Markup (`index.html`)**
   - Renders a centered `.container` containing `<h1>Refresh Me</h1>` and two side-by-side `.dice` blocks (`Player 1` with `img.img1` and `Player 2` with `img.img2`), both initially pointing to `dice6.png`.
   - Loads [`index.js`](./index.js) right before the closing `</body>` tag so both `<img>` elements and the `<h1>` element exist in the DOM when the script runs.
2. **Player 1 Random Roll & Image Swap (`index.js`)**
   - Generates a uniform random integer from `1` to `6` via `Math.floor(Math.random() * 6) + 1` and stores it in `randomNumber1`.
   - Builds the matching image filename `"dice" + randomNumber1 + ".png"` (`dice1.png`–`dice6.png`), selects `document.querySelectorAll("img")[0]`, and updates its `src` attribute with `setAttribute("src", randomImageSource)`.
3. **Player 2 Random Roll & Image Swap (`index.js`)**
   - Independently generates `randomNumber2` (`1`–`6`) using `Math.floor(Math.random() * 6) + 1`.
   - Builds `"dice" + randomNumber2 + ".png"` and updates `document.querySelectorAll("img")[1]` via `setAttribute("src", randomImageSource2)`.
4. **Winner Evaluation & Banner Update (`index.js`)**
   - Compares `randomNumber1` against `randomNumber2` and updates `document.querySelector("h1").innerHTML` with the round outcome:
     - `randomNumber1 > randomNumber2` → `"🚩 Play 1 Wins!"`
     - `randomNumber2 > randomNumber1` → `"Player 2 Wins! 🚩"`
     - `randomNumber1 === randomNumber2` (`else`) → `"Draw!"`
5. **Visual Styling (`styles.css`)**
   - Styles the page on a charcoal `#393E46` background with `#4ECCA3` teal headings, `'Lobster'` display text (`8rem` with a `5px 0 #232931` shadow) for `h1`, and `'Indie Flower'` (`2rem`) for player labels and the footer (`Sagar Sengupta @2023`).

### Behavior Summary

| Condition in `index.js` | Example Roll | `<h1>` Banner Text | DOM Image Update |
| :--- | :--- | :--- | :--- |
| Pre-script static HTML | Default (`6` vs `6`) | `Refresh Me` | Both `<img>` tags start at `dice6.png` |
| `randomNumber1 > randomNumber2` | `6` vs `2` | `🚩 Play 1 Wins!` | `img1` → `dice6.png`, `img2` → `dice2.png` |
| `randomNumber2 > randomNumber1` | `1` vs `5` | `Player 2 Wins! 🚩` | `img1` → `dice1.png`, `img2` → `dice5.png` |
| `randomNumber1 === randomNumber2` | `4` vs `4` | `Draw!` | `img1` & `img2` → matching `diceN.png` |

### Logic Flow

```mermaid
flowchart TD
    A["Page loads or user refreshes browser"] --> B["Parse index.html: 'Refresh Me' and default dice6.png images"]
    B --> C["Execute index.js: roll randomNumber1 = Math.floor(Math.random() * 6) + 1"]
    C --> D["Set img[0] src to 'dice' + randomNumber1 + '.png'"]
    D --> E["Roll randomNumber2 = Math.floor(Math.random() * 6) + 1"]
    E --> F["Set img[1] src to 'dice' + randomNumber2 + '.png'"]
    F --> G{"Compare randomNumber1 vs randomNumber2"}
    G -- "randomNumber1 > randomNumber2" --> H["Update h1 to '🚩 Play 1 Wins!'"]
    G -- "randomNumber2 > randomNumber1" --> I["Update h1 to 'Player 2 Wins! 🚩'"]
    G -- "Equal (else)" --> J["Update h1 to 'Draw!'"]
```

---

## Key Features

- **Instant Refresh-to-Roll Loop**: Every page load or browser refresh immediately rolls two independent six-sided dice (`1`–`6`) with zero setup screens.
- **Custom Six-Sided Dice Assets**: Includes dedicated PNG faces ([`dice1.png`](./dice1.png) through [`dice6.png`](./dice6.png)) dynamically mapped by number.
- **Automatic Winner & Draw Banners**: Compares both rolls on load and updates the `<h1>` headline to announce **Player 1**, **Player 2**, or **Draw!**.
- **Stylized Retro Presentation**: Combines `#393E46` slate background, `#4ECCA3` teal accents, and Google Fonts (`Lobster` and `Indie Flower`).
- **Zero External Dependencies**: Pure HTML5, CSS3, and ES6+ JavaScript — runs directly in any modern browser.

---

## Project Structure

```text
Dice-Game/
├── .github/
│   └── workflows/
│       └── deploy.yml                 # GitHub Pages static deployment workflow
├── docs/
│   ├── demo/
│   │   └── dice-demo.gif              # Animated browser-refresh gameplay walkthrough
│   └── screenshots/
│       ├── 01-initial-state.png       # Static HTML default state ('Refresh Me', dice6.png)
│       ├── 02-player1-wins.png        # Player 1 winning roll ('🚩 Play 1 Wins!')
│       ├── 03-player2-wins.png        # Player 2 winning roll ('Player 2 Wins! 🚩')
│       └── 04-draw-result.png         # Tied roll outcome ('Draw!')
├── dice1.png                          # Dice face 1 asset
├── dice2.png                          # Dice face 2 asset
├── dice3.png                          # Dice face 3 asset
├── dice4.png                          # Dice face 4 asset
├── dice5.png                          # Dice face 5 asset
├── dice6.png                          # Dice face 6 asset (default template face)
├── favicon.svg                        # Scalable vector browser tab icon logo
├── favicon.ico                        # Multi-resolution ICO favicon (16x16, 32x32, 48x48)
├── favicon-32x32.png                  # 32x32 PNG browser tab icon
├── logo.png                           # 256x256 Dice Game app icon & Apple touch icon
├── index.html                         # Page markup, favicon links, player blocks & script tag
├── styles.css                         # Charcoal theme, Lobster/Indie Flower typography & layout
├── index.js                           # Random roll generation, img src updates & winner check
└── README.md                          # Project documentation, demo & working guide
```

---

## Getting Started

### Play Online

- **Live App:** [sagarsen2003.github.io/Dice-Game](https://sagarsen2003.github.io/Dice-Game/) (deployed automatically from `main` via [deploy.yml](./.github/workflows/deploy.yml))

### Prerequisites

- Any modern web browser (Chrome, Edge, Firefox, or Safari)
- Internet connection (to load the `'Lobster'` and `'Indie Flower'` fonts from Google Fonts)

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Sagarsen2003/Dice-Game.git
cd Dice-Game

# 2. Option A: Serve locally over HTTP
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser (or open [`index.html`](./index.html) directly) and refresh the page (`F5` / `Ctrl+R` / `Cmd+R`) to roll the dice.

---

## Author

**Sagar Sengupta**
- GitHub: [@Sagarsen2003](https://github.com/Sagarsen2003)

*Built with vanilla HTML5, CSS3, and JavaScript.*
