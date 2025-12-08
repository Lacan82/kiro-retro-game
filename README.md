# 🎮 Kiro Arena - Retro Survival Arena Game

A fast-paced, browser-based survival arena game built with vanilla JavaScript and HTML5 Canvas. Fight waves of enemies, collect XP orbs, level up with strategic upgrades, and survive in an expansive scrolling world - all with immersive sound effects!

![Kiro Arena](kiro-logo.png)

## 🚀 Play Now

Simply open `index.html` in any modern web browser - no installation or build process required!

## 🎵 New: Complete Audio System

Experience the game with immersive sound effects:
- 🔫 **Projectile Fire**: Satisfying pew sounds with pitch variation
- 💥 **Enemy Hits & Explosions**: Impact feedback and explosive death sounds
- 💔 **Player Damage**: Clear hurt sound when taking damage
- ✨ **XP Collection**: Pleasant ding when collecting experience orbs
- 🎺 **Level Up**: Triumphant 4-note fanfare (C-E-G-C)
- 🎮 **UI Sounds**: Click feedback for menus and selections
- 💀 **Game Over**: Dramatic descending melody
- 🔇 **Mute Toggle**: Press **M** to mute/unmute all sounds

## ✨ Features

### Core Gameplay
- **Expansive World**: Explore a 2000x2000 pixel world with smooth camera following
- **Wave-Based Survival**: Face increasingly difficult waves of enemies
- **Fast-Paced Combat**: Faster shooting speed (30 frame cooldown) for intense action
- **Auto-Targeting**: Automatic projectile system that fires at visible enemies
- **Boss Encounters**: Epic boss fights with massive health pools
- **Progressive Difficulty**: Enemy speed and spawn rates increase over time

### XP & Leveling System
- **XP Orbs**: Enemies drop collectible XP orbs on death
- **Magnetic Collection**: XP orbs are pulled toward you (2x faster than before!)
- **Strategic Upgrades**: Choose from 3 random upgrades each level
- **Upgrade Menu**: Navigate with arrow keys, confirm with Enter/Space
- **Visual XP Bar**: Track progress with a purple bar at the bottom
- **Scaling Requirements**: Each level requires 20% more XP

### Available Upgrades
Choose wisely when you level up:
- 💪 **Damage Up**: +1 damage per projectile
- ⚡ **Attack Speed**: -5 attack cooldown (minimum 15)
- 🏃 **Move Speed**: +0.3 movement speed
- ❤️ **Max Health**: +1 maximum health
- 🩹 **Heal**: Restore to full health
- 🧲 **Pickup Range**: +20 pickup radius for XP orbs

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
- **Attack**: Automatic (fires at nearest visible enemy)
- **Start Game**: SPACE or Click
- **Restart**: R key or Click (when game over)
- **Mute Audio**: M key
- **Level Up Menu**:
  - Arrow Keys (Up/Down/Left/Right): Navigate upgrades
  - Enter or Space: Confirm selection
  - Number Keys (1/2/3): Direct selection

### Objective
- Survive as long as possible in the expansive arena
- Defeat enemies and collect XP orbs to level up
- Choose strategic upgrades to match your playstyle
- Beat your high score!

### Tips
- Keep moving to avoid enemy swarms - you can outrun them!
- XP orbs are magnetic - get close and they'll come to you
- Choose upgrades strategically based on your situation
- Attack Speed upgrades stack for rapid-fire action
- Pickup Range makes XP collection much easier
- Boss enemies give 5x more XP than normal enemies
- The camera follows you - explore the full 2000x2000 world!

## 🛠️ Technical Details

### Built With
- **HTML5 Canvas**: 2D rendering engine with camera system
- **Web Audio API**: Programmatic sound generation (no audio files needed!)
- **Vanilla JavaScript**: No frameworks or dependencies
- **CSS3**: Minimal styling for dark theme
- **LocalStorage API**: High score and audio settings persistence

### Architecture
- Single-file application (`index.html`)
- 60 FPS game loop using `requestAnimationFrame`
- Camera system with smooth following and screen shake
- Entity-based system (players, enemies, projectiles, XP orbs, particles)
- Particle system with 500-particle limit for performance
- Audio system with volume controls and mute functionality
- Progressive difficulty scaling

### Browser Compatibility
Works in all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari

## 📊 Game Stats

- **World Size**: 2000x2000 pixels (scrolling camera)
- **Viewport**: 800x600 pixels
- **Max Particles**: 500 simultaneous
- **Enemy Types**: Multiple variants with different stats
- **Upgrade Types**: 6 strategic choices per level
- **Attack Speed**: 30 frame cooldown (0.5 seconds at 60 FPS)
- **XP Magnet Speed**: 4 pixels/frame (2x faster!)
- **Sound Effects**: 8 unique procedurally generated sounds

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
├── index.html              # Main game (complete with audio)
├── arena-survivor.html     # Development version
├── kiro-logo.png           # Player sprite
├── README.md               # This file
├── test-audio.html         # Audio system test
├── test-confetti.html      # Confetti effect test
├── test-particles.html     # Particle system test
└── .kiro/                  # Development specs and steering
    ├── specs/
    │   ├── arena-survivor/
    │   │   ├── requirements.md
    │   │   ├── design.md
    │   │   └── tasks.md
    │   ├── arena-survivor-sound/
    │   │   └── tasks.md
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
- ✅ Expansive scrolling world with camera system
- ✅ Complete audio system with Web Audio API
- ✅ XP orb collection with magnetic pull
- ✅ Strategic upgrade system with menu navigation
- ✅ Arrow key navigation + Enter/Space confirmation
- ✅ Particle system (trails, explosions, sparkles, hit effects)
- ✅ Refined movement physics with acceleration/friction
- ✅ Progressive experience and leveling system
- ✅ Screen shake on collisions
- ✅ Audio settings persistence (mute state)
- ✅ Visual feedback for all game events

## 🎮 Game Mechanics

### Movement Physics
- **Acceleration**: 0.4 (gradual speed increase)
- **Max Speed**: 3.0 pixels/frame (base)
- **Friction**: 0.85 (smooth deceleration)

### Combat System
- **Attack Interval**: 30 frames (~0.5 seconds at 60 FPS)
- **Projectile Speed**: 6 pixels/frame (base)
- **Auto-Targeting**: Fires at nearest visible enemy on screen
- **Damage**: 1 per projectile (base)

### Experience System
- **XP Orbs**: Drop from defeated enemies
- **Magnet Range**: 100 pixels
- **Pull Speed**: 4 pixels/frame
- **Pickup Radius**: 50 pixels (base)
- **Level 1→2**: 100 XP
- **Level 2→3**: 120 XP
- **Level 3→4**: 144 XP
- **Formula**: XP required increases by 20% per level

### Audio System
- **Sound Generation**: Web Audio API oscillators and noise
- **Volume Control**: Master, SFX, and Music channels
- **Mute Toggle**: M key with visual feedback
- **Settings Persistence**: Saved to localStorage
- **Browser Compatibility**: Handles autoplay policies automatically

## 🏆 Credits

Built with Kiro AI - An AI-powered development environment

## 📄 License

This project is open source and available for educational purposes.

---

**Enjoy the game! Try to beat your high score! 🎯**
