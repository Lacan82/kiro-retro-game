# 🎮 Kiro Arena - Retro Survival Arena Game

A fast-paced, browser-based survival arena game built with vanilla JavaScript and HTML5 Canvas. Fight waves of enemies, collect power-ups, and climb the experience ladder in this retro-styled arcade shooter!

![Kiro Arena](kiro-logo.png)

## 🚀 Play Now

Simply open `index.html` in any modern web browser - no installation or build process required!

## ✨ Features

### Core Gameplay
- **Wave-Based Survival**: Face increasingly difficult waves of enemies
- **Auto-Targeting Combat**: Automatic projectile system that fires at the nearest enemy
- **Boss Encounters**: Epic boss fights every 5 waves
- **Progressive Difficulty**: Enemy speed and spawn rates increase with each wave

### Power-Up System
All power-ups are **permanent** and **stack** for continuous progression:
- 🛡️ **Shield**: Absorbs one hit from enemies (stacks infinitely)
- 🎯 **Multi-Shot**: Fire 3 bullets at once (center + spread pattern)
- 💥 **Damage Boost**: Increase projectile damage (+1 per pickup)
- ⚡ **Speed Boost**: Increase projectile speed (+2 per pickup)

### Experience & Leveling
- **Progressive XP System**: Gain experience by defeating enemies
- **Level Up Rewards**: Automatically receive a random power-up on level up
- **Visual XP Bar**: Track your progress with a purple experience bar at the bottom
- **Scaling Requirements**: Each level requires 20% more XP than the previous

### Visual Effects
- 🌟 **Trail Particles**: Purple/blue trails follow your movement
- 💥 **Hit Effects**: Small burst particles when projectiles hit enemies
- 🔥 **Explosion Effects**: Radial particle explosions on enemy death and collisions
- ✨ **Sparkle Effects**: Colorful particles when collecting power-ups
- 🎊 **Confetti Celebration**: Screen-wide confetti when beating your high score
- 📳 **Screen Shake**: Impact feedback on collisions

### Game Features
- **High Score Persistence**: Your best score is saved locally
- **Smooth Movement**: Acceleration-based physics with friction
- **Multiple Control Schemes**: WASD or Arrow Keys
- **Responsive UI**: Real-time stats and power-up indicators

## 🎯 How to Play

### Controls
- **Movement**: WASD or Arrow Keys
- **Attack**: Automatic (fires at nearest enemy)
- **Start/Restart**: SPACE or Click

### Objective
- Survive as long as possible
- Defeat enemies to gain experience and level up
- Collect power-ups to become stronger
- Beat your high score!

### Tips
- Keep moving to avoid enemy swarms
- Shields stack - collect multiple for extra protection
- Power-ups are permanent - every pickup makes you stronger
- Boss enemies are slower but much tankier
- Experience bar fills faster with boss kills (50 XP vs 10 XP)

## 🛠️ Technical Details

### Built With
- **HTML5 Canvas**: 2D rendering engine
- **Vanilla JavaScript**: No frameworks or dependencies
- **CSS3**: Minimal styling for dark theme
- **LocalStorage API**: High score persistence

### Architecture
- Single-file application (`index.html`)
- 60 FPS game loop using `requestAnimationFrame`
- Entity-based system (players, enemies, projectiles, particles)
- Particle system with 500-particle limit for performance
- Progressive difficulty scaling

### Browser Compatibility
Works in all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari

## 📊 Game Stats

- **Canvas Size**: 800x600 pixels
- **Max Particles**: 500 simultaneous
- **Enemy Types**: Normal enemies + Boss variants
- **Power-Up Types**: 4 (Shield, Multi-Shot, Damage, Speed)
- **Wave Interval**: Decreases by 8 frames per wave (minimum 30 frames)

## 🎨 Visual Design

- **Theme**: Dark retro aesthetic
- **Color Palette**: 
  - Kiro Purple: `#790ECB`
  - Dark backgrounds: `#1a1a2e`, `#0f3460`
  - Accent colors: Gold, Cyan, Pink
- **Font**: Courier New (monospace)

## 📝 Development

### Project Structure
```
kiro-retro-game/
├── index.html          # Complete game (HTML + CSS + JS)
├── kiro-logo.png       # Player sprite
├── README.md           # This file
├── test-confetti.html  # Confetti effect test
├── test-particles.html # Particle system test
└── .kiro/              # Development specs and steering
    ├── specs/
    │   └── game-enhancements/
    │       ├── requirements.md
    │       ├── design.md
    │       └── tasks.md
    └── steering/
        ├── product.md
        ├── tech.md
        └── structure.md
```

### Key Features Implemented
- ✅ Score persistence with localStorage
- ✅ Particle system (trails, explosions, sparkles, confetti, hit effects)
- ✅ Refined movement physics with acceleration/friction
- ✅ Progressive experience and leveling system
- ✅ Stacking power-up system
- ✅ Screen shake on collisions
- ✅ Multi-shot with center + spread pattern
- ✅ Visual feedback for all game events

## 🎮 Game Mechanics

### Movement Physics
- **Acceleration**: 0.5 (gradual speed increase)
- **Max Speed**: 2.8 pixels/frame
- **Friction**: 0.85 (smooth deceleration)

### Combat System
- **Attack Interval**: 45 frames (~0.75 seconds at 60 FPS)
- **Projectile Speed**: 6 pixels/frame (base)
- **Auto-Targeting**: Fires at nearest enemy

### Experience System
- **Normal Enemy**: 10 XP
- **Boss Enemy**: 50 XP
- **Level 1→2**: 100 XP
- **Level 2→3**: 120 XP
- **Level 3→4**: 144 XP
- **Formula**: XP required increases by 20% per level

## 🏆 Credits

Built with Kiro AI - An AI-powered development environment

## 📄 License

This project is open source and available for educational purposes.

---

**Enjoy the game! Try to beat your high score! 🎯**
