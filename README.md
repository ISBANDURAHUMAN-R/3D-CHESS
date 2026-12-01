# ◈ Wizard's Chess 3D — Gothic Cathedral

<p align="center">
  <img src="assets/banner.png" alt="3D-CHESS Banner" width="100%">
</p>

<p align="center">
  A cinematic 3D chess experience set inside a gothic cathedral, featuring intelligent AI and spectacular piece-shattering effects.
</p><p align="center">
  <a href="https://isbandurahuman-r.github.io/3D-CHESS/">
    <img src="https://img.shields.io/badge/PLAY-LIVE_CHESS-DC143C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Play Wizard's Chess 3D">
  </a>
</p>
<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/3D-CHESS/actions/workflows/ci.yml">
    <img src="https://github.com/ISBANDURAHUMAN-R/3D-CHESS/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Three.js-r128-black?style=for-the-badge&logo=threedotjs&logoColor=white">
  <img src="https://img.shields.io/badge/WebGL-2.0-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/JavaScript-ES6+-yellow?style=for-the-badge&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/chess.js-Rules_Engine-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Tailwind_CSS-Styling-blue?style=for-the-badge&logo=tailwindcss&logoColor=white">
</p>

---


## ✴︎ About

Wizard's Chess 3D is a browser-based three-dimensional chess game set inside a vaulted gothic cathedral. Built with Three.js and WebGL, it combines standard chess rule enforcement with cinematic capture animations and real-time procedural audio synthesis.

The experience features intelligent chess AI, immersive 3D camera controls, and dynamic piece-shattering effects that transform every capture into a visual spectacle.

## ❖ Key Features

- **Complete Chess Rules:** Standard FIDE chess rules powered by `chess.js`, including legal moves, check, checkmate, castling, en passant, and pawn promotion.
- **3D Capture Effects:** Captured pieces disintegrate into dynamic physics debris through cinematic shattering animations.
- **Chess AI:** Single-player mode against a heuristic minimax AI with alpha-beta pruning.
- **Local Multiplayer:** Two-player pass-and-play mode.
- **Procedural Audio:** Real-time Web Audio API synthesis for movement, impact, and check alerts.
- **Orbital Camera:** Interactive 3D camera with White, Black, Overhead, and Free Orbit perspectives.
- **Gothic Environment:** Immersive cathedral setting rendered through Three.js and WebGL.

## ➴ System Architecture

```mermaid
flowchart TD
    A["User Interaction"] --> B["3D Raycasting & Selection"]
    A --> C["Camera Controls"]
    B --> D["Chess Rules Engine"]
    D --> E{"Legal Move?"}
    E -->|No| F["Reject Move & Error Feedback"]
    E -->|Yes| G["Update Chess State"]
    G --> H{"AI Turn?"}
    H -->|Yes| I["Minimax AI"]
    I --> G
    H -->|No| J["3D Animation Engine"]
    G --> K{"Piece Captured?"}
    K -->|Yes| L["Shatter & Debris Effects"]
    K -->|No| J
    L --> M["Three.js Scene"]
    J --> M
    M --> N["WebGL Renderer"]
    G --> O["Procedural Audio Engine"]
    O --> P["Web Audio API"]
```

## ➵ Quick Start

Run the project locally using a development server:

```bash
python -m http.server 8000
```

Alternatively, use Node.js:

```bash
npx serve .
```

Open the displayed local server address in your browser.

## ⬢ Technologies Used

| Technology | Purpose |
|---|---|
| Three.js (r128) | 3D rendering and scene management |
| WebGL | Hardware-accelerated graphics |
| HTML5 Canvas | Rendering surface |
| chess.js | Chess rules and move validation |
| Tailwind CSS | User interface styling |
| Web Audio API | Procedural sound synthesis |
| JavaScript | Game logic and interactions |
| GSAP | Animation interpolation |

## ⟡ Requirements

- Modern web browser with WebGL 2.0 support.
- Chrome, Edge, Firefox, or Safari.
- Python 3 or Node.js for local development server.

## ▲ Installation

```bash
git clone https://github.com/ISBANDURAHUMAN-R/3D-CHESS.git

cd 3D-CHESS

python -m http.server 8000
```

Visit `http://localhost:8000` in your browser.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

An independently developed 3D chess experience combining traditional chess strategy, intelligent AI, and cinematic WebGL graphics.
