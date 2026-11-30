## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/3D-CHESS/actions/workflows/ci.yml"><img src="https://github.com/ISBANDURAHUMAN-R/3D-CHESS/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>   <img src="https://img.shields.io/badge/Three.js-r128-000000?logo=threedotjs&logoColor=white" alt="Three.js r128">   <img src="https://img.shields.io/badge/chess.js-Rules%20Engine-769656" alt="chess.js">   <img src="https://img.shields.io/badge/WebGL-2.0-990000?logo=webgl&logoColor=white" alt="WebGL 2.0">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
```text
3D-CHESS/
├── .github/
│   └── workflows/
├── assets/
│   └── banner.png
├── .gitignore
├── index.html
├── LICENSE
├── README.md
└── wizard_s_chess_gothic_cathedral_3d.html
```
```

❖ Key Features

- Full standard FIDE chess rules validation using `chess.js`, covering legal moves, check, checkmate, castling, en passant, and pawn promotion.
- Piece-shattering combat animations where captured pieces disintegrate into dynamic 3D physics debris.
- Single-player mode against a heuristic minimax chess AI alongside a local two-player pass-and-play mode.
- Real-time procedural audio synthesizer generating movement slides, impact crashes, and check alerts via the Web Audio API.
- Orbital 3D camera controls with preset viewing perspectives (White, Black, Overhead, Free Orbit).

➵ Quick Start



⬢ Technologies Used

- **3D Rendering:** Three.js (r128), WebGL, HTML5 Canvas
- **Chess Logic & AI:** chess.js, Heuristic Minimax with Alpha-Beta Pruning
- **UI & Audio:** Tailwind CSS, Web Audio API

➴ System Architecture

```mermaid
graph TD
    subgraph UIControls ["User Interaction\nLayer"]
        MouseRay["Raycaster\n3D<br/>Picking"] --> Selection["Piece\nSelection<br/>& Move\nTarget"]
        CamControl["Orbit Controls<br/>&\nPresets"] --> Camera["Perspective<br/>Camer\na"]
    end

    subgraph ChessCore ["Rules & AI\nValidation"]
        Selection --> RuleEngine["chess.js<br/>Rules\nEngine"]
        MoveValidator{"Legal Move?"}
        RuleEngine --> MoveValidator
        MoveValidator -- No --> Reject["Shake\nAnimation<br/>& Error\nTone"]
        MoveValidator -- Yes --> MoveExecute["Execute\nState<br/>Mutation"]
        TurnCheck{"Turn Done?"}
        MoveExecute --> TurnCheck
        TurnCheck -- AI Mode --> MinimaxAI["Heuristic\nMinimax<br/>Alpha-Beta\nPruning"]
        MinimaxAI --> MoveExecute
    end

    subgraph GraphicsEngine ["Three.js Render Loop"]
        MoveExecute --> PieceTween["GSAP /\nLinear<br/>Interpolati\non"]
        CaptureCheck{"Captured?"}
        MoveExecute --> CaptureCheck
        CaptureCheck -- Yes --> FractureSim["Debris Physics<br/>&\nShatter FX"]
        PieceTween --> SceneGraph["Gothic\nCathedral<br/>Scene\nGraph"]
        FractureSim --> SceneGraph
        SceneGraph --> WebGL["WebGLRenderer<br/>Pas\ns"]
    end

    subgraph AudioEngine ["Procedural Audio\nSynth"]
        MoveExecute --> SlideAudio["Wood /\nStone<br/>Slide\nOscillator"]
        FractureSim --> ImpactAudio["Noise Buffer\n&<br/>Shatter\nTransient"]
    end
```

```mermaid
flowchart LR
    Init["Load Cathedral<br/>&\nInitialize Board"] --> Pick["Select Piece\nvia<br/>3D Raycaster"]
    Pick --> Validate["Validate\nMove<br/>with\nchess.js"]
    Validate --> Animate["Tween Piece\n&<br/>Shatter\nCaptures"]
    Animate --> AITurn["Compute\nMinimax<br/>AI\nResponse"]
```

⟡ Requirements

- Modern web browser with WebGL 2.0 support (Chrome, Edge, Firefox, Safari)
- Python 3 or Node.js (optional, for local HTTP serving)

▲ Installation



※ Developer

**Isbandu Rahuman R.**

## About The Project

Wizard's Chess 3D is a browser-based three-dimensional chess game set inside a vaulted gothic cathedral rendered with Three.js and WebGL. It pairs complete standard chess rules enforcement with cinematic piece-shattering capture animations and real-time procedural audio synthesis.

## System Architecture

```mermaid
graph TD
    subgraph UIControls ["User Interaction Layer"]
        MouseRay["Raycaster 3D<br/>Picking"] --> Selection["Piece Selection<br/>& Move Target"]
        CamControl["Orbit Controls<br/>& Presets"] --> Camera["Perspective<br/>Camera"]
    end

    subgraph ChessCore ["Rules & AI Validation"]
        Selection --> RuleEngine["chess.js<br/>Rules Engine"]
        MoveValidator{"Legal Move?"}
        RuleEngine --> MoveValidator
        MoveValidator -- No --> Reject["Shake Animation<br/>& Error Tone"]
        MoveValidator -- Yes --> MoveExecute["Execute State<br/>Mutation"]
        TurnCheck{"Turn Done?"}
        MoveExecute --> TurnCheck
        TurnCheck -- AI Mode --> MinimaxAI["Heuristic Minimax<br/>Alpha-Beta Pruning"]
        MinimaxAI --> MoveExecute
    end

    subgraph GraphicsEngine ["Three.js Render Loop"]
        MoveExecute --> PieceTween["GSAP / Linear<br/>Interpolation"]
        CaptureCheck{"Captured?"}
        MoveExecute --> CaptureCheck
        CaptureCheck -- Yes --> FractureSim["Debris Physics<br/>& Shatter FX"]
        PieceTween --> SceneGraph["Gothic Cathedral<br/>Scene Graph"]
        FractureSim --> SceneGraph
        SceneGraph --> WebGL["WebGLRenderer<br/>Pass"]
    end

    subgraph AudioEngine ["Procedural Audio Synth"]
        MoveExecute --> SlideAudio["Wood / Stone<br/>Slide Oscillator"]
        FractureSim --> ImpactAudio["Noise Buffer &<br/>Shatter Transient"]
    end
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Init["Load Cathedral<br/>& Initialize Board"] --> Pick["Select Piece via<br/>3D Raycaster"]
    Pick --> Validate["Validate Move<br/>with chess.js"]
    Validate --> Animate["Tween Piece &<br/>Shatter Captures"]
    Animate --> AITurn["Compute Minimax<br/>AI Response"]
```

## Setup

```bash
git clone https://github.com/ISBANDURAHUMAN-R/3D-CHESS.git
cd 3D-CHESS
```

## Usage

```bash

## Serve Locally Via Python

python -m http.server 8000

## Or Serve Via Node.Js

npx serve .
```

Open `http://localhost:8000` in your web browser.

## Testing

The CI workflow (`Build & Asset Validation`) verifies that `index.html`, Three.js, and `chess.js` references are present. No automated unit test suite is configured; verify gameplay manually in a WebGL 2.0 browser.

## Future Improvements

- Adjustable AI search depth and difficulty tiers.
- PGN/FEN import and export for match replay.
- Online multiplayer support over WebSockets.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, commit your changes, and open a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

