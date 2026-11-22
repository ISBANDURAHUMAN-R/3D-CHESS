<p align="center">
  <img src="assets/banner.png" alt="3D-CHESS Banner" width="100%">
</p>

# ◈ Wizard's Chess 3D — Gothic Cathedral

[![CI](https://github.com/ISBANDURAHUMAN-R/3D-CHESS/actions/workflows/ci.yml/badge.svg)](https://github.com/ISBANDURAHUMAN-R/3D-CHESS/actions/workflows/ci.yml)

## ◆ About the Project
Wizard's Chess 3D is a browser-based three-dimensional chess game set inside a vaulted gothic cathedral rendered with Three.js and WebGL. It pairs complete standard chess rules enforcement with cinematic piece-shattering capture animations and real-time procedural audio synthesis.

## ❖ Key Features
- Full standard FIDE chess rules validation using `chess.js`, covering legal moves, check, checkmate, castling, en passant, and pawn promotion.
- Piece-shattering combat animations where captured pieces disintegrate into dynamic 3D physics debris.
- Single-player mode against a heuristic minimax chess AI alongside a local two-player pass-and-play mode.
- Real-time procedural audio synthesizer generating movement slides, impact crashes, and check alerts via the Web Audio API.
- Orbital 3D camera controls with preset viewing perspectives (White, Black, Overhead, Free Orbit).

## ◆ System Architecture
```mermaid
graph TD
    subgraph UIControls ["&nbsp; User Interaction Layer &nbsp;"]
        MouseRay["&nbsp; Raycaster 3D &nbsp;<br/>&nbsp; Picking &nbsp;"] --> Selection["&nbsp; Piece Selection &nbsp;<br/>&nbsp; &amp; Move Target &nbsp;"]
        CamControl["&nbsp; Orbit Controls &nbsp;<br/>&nbsp; &amp; Presets &nbsp;"] --> Camera["&nbsp; Perspective &nbsp;<br/>&nbsp; Camera &nbsp;"]
    end

    subgraph ChessCore ["&nbsp; Rules &amp; AI Validation &nbsp;"]
        Selection --> RuleEngine["&nbsp; chess.js &nbsp;<br/>&nbsp; Rules Engine &nbsp;"]
        MoveValidator{"&nbsp; Legal Move? &nbsp;"}
        RuleEngine --> MoveValidator
        MoveValidator -- No --> Reject["&nbsp; Shake Animation &nbsp;<br/>&nbsp; &amp; Error Tone &nbsp;"]
        MoveValidator -- Yes --> MoveExecute["&nbsp; Execute State &nbsp;<br/>&nbsp; Mutation &nbsp;"]
        TurnCheck{"&nbsp; Turn Done? &nbsp;"}
        MoveExecute --> TurnCheck
        TurnCheck -- AI Mode --> MinimaxAI["&nbsp; Heuristic Minimax &nbsp;<br/>&nbsp; Alpha-Beta Pruning &nbsp;"]
        MinimaxAI --> MoveExecute
    end

    subgraph GraphicsEngine ["&nbsp; Three.js 3D Render Loop &nbsp;"]
        MoveExecute --> PieceTween["&nbsp; GSAP / Linear &nbsp;<br/>&nbsp; Interpolation &nbsp;"]
        CaptureCheck{"&nbsp; Captured? &nbsp;"}
        MoveExecute --> CaptureCheck
        CaptureCheck -- Yes --> FractureSim["&nbsp; Debris Physics &nbsp;<br/>&nbsp; &amp; Shatter FX &nbsp;"]
        PieceTween --> SceneGraph["&nbsp; Gothic Cathedral &nbsp;<br/>&nbsp; Scene Graph &nbsp;"]
        FractureSim --> SceneGraph
        SceneGraph --> WebGL["&nbsp; WebGLRenderer &nbsp;<br/>&nbsp; Pass &nbsp;"]
    end

    subgraph AudioEngine ["&nbsp; Procedural Audio Synth &nbsp;"]
        MoveExecute --> SlideAudio["&nbsp; Wood / Stone &nbsp;<br/>&nbsp; Slide Oscillator &nbsp;"]
        FractureSim --> ImpactAudio["&nbsp; Noise Buffer &amp; &nbsp;<br/>&nbsp; Shatter Transient &nbsp;"]
    end
```

## ⬢ Technologies Used
- Three.js (r128)
- WebGL & HTML5 Canvas
- chess.js
- Tailwind CSS
- Web Audio API

## § Requirements
- Modern web browser with WebGL 2.0 support (Chrome, Edge, Firefox, Safari)

## ▲ Installation & Execution
```bash
# Serve locally via Python
python -m http.server 8000

# Or serve via Node.js
npx serve .
```
Open `http://localhost:8000` in your web browser.

## ※ Developer
Developer: ISBANDU RAHUMAN R  
GitHub: https://github.com/ISBANDURAHUMAN-R
