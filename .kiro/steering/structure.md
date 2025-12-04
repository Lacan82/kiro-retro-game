# Project Structure

## Root Files
- `index.html`: Complete game implementation (HTML, CSS, JavaScript)
- `kiro-logo.png`: Player character sprite

## Configuration
- `.kiro/steering/`: AI assistant steering rules
  - `App-building-rules.md`: Workshop-specific development guidelines
  - `game-style-guide.md`: Visual design and color scheme guidelines
  - `product.md`: Product overview and core gameplay description
  - `tech.md`: Technology stack and development workflow
  - `structure.md`: This file - project organization reference

## Code Organization (within index.html)

### HTML Structure
- Canvas element (`#gameCanvas`) at 800x600 resolution
- Minimal markup - game is canvas-driven

### CSS Styles
- Dark theme with centered canvas layout
- Kiro brand colors (purple-500 #790ECB, dark backgrounds)
- Responsive flexbox centering

### JavaScript Architecture
- **Game State**: State machine (start/playing/gameOver), score, wave tracking
- **Player System**: Position, velocity, movement, auto-attack, power-ups
- **Enemy System**: Spawning, AI movement, health, boss variants
- **Projectile System**: Auto-targeting, collision detection
- **Power-up System**: Spawn logic, pickup detection, timed effects
- **Input Handling**: Keyboard (WASD/arrows) and mouse events
- **Rendering**: Canvas drawing functions for all entities and UI
- **Game Loop**: Update and draw cycle at 60 FPS

## Key Conventions
- Single-file architecture for simplicity
- No external dependencies or build tools
- Entity arrays for game objects (enemies, projectiles, powerUps)
- Collision detection via distance calculations
- Timer-based systems using frame counters
- Inline documentation for complex game logic
