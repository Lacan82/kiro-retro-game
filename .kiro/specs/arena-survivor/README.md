# Arena Survivor - Spec Overview

## What is Arena Survivor?

Arena Survivor is a retro-style survivors-like game featuring:
- **Large World**: 2000x2000 pixel arena with 800x600 viewport
- **Smooth Camera**: Lerp-based camera follow with screen shake
- **Physics Movement**: Acceleration, friction, and velocity-based controls
- **Auto-Combat**: Automatic targeting and projectile firing
- **Enemy AI**: Three enemy types with pursuit behavior
- **XP System**: Collect orbs, level up, choose upgrades
- **Progressive Difficulty**: Time-based enemy spawning and scaling

## Key Differences from Kiro Arena

| Feature | Kiro Arena | Arena Survivor |
|---------|------------|----------------|
| World Size | Fixed canvas | Large world (2000x2000) |
| Camera | Static | Smooth follow with lerp |
| Movement | Direct velocity | Acceleration + friction |
| Combat | Manual targeting | Auto-targeting nearest enemy |
| Progression | Wave-based | XP and level-up upgrades |
| Enemies | Spawn at edges of screen | Spawn at world edges |
| Power-ups | Collectible items | Upgrade selection on level-up |

## Spec Documents

### 📋 requirements.md
Contains 15 requirements with detailed acceptance criteria covering:
- World and camera system
- Player movement and physics
- Combat and damage systems
- Enemy behavior and spawning
- XP collection and leveling
- Upgrade selection
- UI and game states

### 🎨 design.md
Comprehensive technical design including:
- Architecture overview
- Component interfaces and data structures
- Camera system with lerp and shake
- Physics-based movement system
- Enemy AI and spawning logic
- Collision detection algorithms
- XP and upgrade systems
- 16 correctness properties for testing

### ✅ tasks.md
Implementation plan with 16 major tasks and 40+ sub-tasks:
1. Core game loop and structure
2. Camera system
3. Player movement
4. Combat system
5. Enemy system
6. Collision detection
7. XP and collection
8. Leveling system
9. Upgrade system
10. Visual effects
11. HUD and UI
12. Game states
13. Score and time tracking
14. Difficulty scaling
15. Polish and optimization
16. Testing and bug fixes

## Getting Started

### Option 1: Follow the Spec Workflow
1. Review requirements.md
2. Review design.md
3. Open tasks.md in Kiro
4. Click "Start task" on task 1
5. Work through tasks sequentially

### Option 2: Quick Start
Ask Kiro to:
```
"Implement Arena Survivor following the spec at .kiro/specs/arena-survivor/"
```

### Option 3: Incremental Development
Start with core systems:
1. "Implement tasks 1-3 from arena-survivor spec" (Core + Camera + Movement)
2. Test and verify
3. "Implement tasks 4-6" (Combat + Enemies + Collision)
4. Test and verify
5. Continue with remaining tasks

## Key Technical Concepts

### Camera System
```javascript
// Smooth follow with lerp
camera.x += (player.x - camera.x) * 0.1;

// World to screen conversion
screenX = worldX - camera.x + CANVAS_WIDTH/2;
```

### Physics Movement
```javascript
// Acceleration-based
vx += ax * acceleration;
vx *= friction;
vx = clamp(vx, -maxSpeed, maxSpeed);
```

### Auto-Targeting
```javascript
// Find nearest enemy
let nearest = findNearestEnemy();
// Fire toward nearest
let angle = atan2(nearest.y - player.y, nearest.x - player.x);
```

### XP and Leveling
```javascript
// On enemy death
spawnXPOrb(enemy.x, enemy.y, enemy.xpValue);

// On collection
player.xp += orb.value;
if (player.xp >= player.xpToNextLevel) {
  levelUp();
}
```

## Testing Strategy

The spec includes correctness properties for property-based testing:
- Camera bounds clamping
- Diagonal speed normalization
- Velocity clamping
- Auto-attack targeting
- Collision detection
- XP collection and leveling

Use fast-check for JavaScript property-based testing.

## Architecture Highlights

### Single-File Structure
```
index.html
├── HTML (canvas element)
├── CSS (minimal styling)
└── JavaScript
    ├── Constants
    ├── Game State
    ├── Player System
    ├── Camera System
    ├── Enemy System
    ├── Projectile System
    ├── XP System
    ├── Upgrade System
    ├── Collision System
    ├── Rendering
    └── Game Loop
```

### State Machine
```
start → playing ⇄ levelUpMenu
  ↓
gameOver → start
```

### Entity Management
- Arrays for enemies, projectiles, xpOrbs
- Circle-based collision detection
- World-space coordinates with camera conversion

## Next Steps

1. **Review the spec documents** to understand the full scope
2. **Choose your implementation approach** (full spec workflow, quick start, or incremental)
3. **Start with task 1** to set up the foundation
4. **Test frequently** as you implement each system
5. **Iterate and polish** once core gameplay is working

## Questions?

Ask Kiro to:
- Explain any requirement in detail
- Clarify design decisions
- Help implement specific tasks
- Debug issues during development
- Suggest improvements or extensions

---

**Ready to build Arena Survivor!** 🎮
