# Technology Stack

## Core Technologies
- **HTML5 Canvas**: Primary rendering engine for game graphics
- **Vanilla JavaScript**: Game logic, no frameworks or build tools
- **CSS3**: Basic styling for canvas container and page layout

## Architecture
- Single-file application (`index.html`) with embedded styles and scripts
- Canvas-based 2D rendering using `CanvasRenderingContext2D`
- Game loop using `requestAnimationFrame` for 60 FPS target
- Event-driven input handling (keyboard and mouse)

## Game Systems
- Entity management with arrays for enemies, projectiles, and power-ups
- Collision detection using distance calculations
- State machine for game flow (start, playing, gameOver)
- Timer-based systems for spawning, cooldowns, and power-up durations

## Assets
- `kiro-logo.png`: Player sprite image
- Inline styles for dark theme UI
- Programmatic drawing for enemies, projectiles, and effects

## Running the Game
- Open `index.html` directly in any modern browser
- No build process, compilation, or dependencies required
- Works offline once loaded

## Development Workflow
- Edit `index.html` directly for all changes
- Refresh browser to see updates
- Use browser DevTools console for debugging
- Test in Chrome/Firefox/Edge for best compatibility
