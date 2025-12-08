# Design Document - Arena Survivor

## Overview

Arena Survivor is a survivors-like game built with vanilla JavaScript and HTML5 Canvas. The game features a large world with camera follow mechanics, smooth physics-based movement, auto-attacking combat, enemy AI, XP collection, level-up upgrades, and progressive difficulty scaling. The architecture emphasizes clean separation between game systems while maintaining a single-file implementation for simplicity.

## Architecture

### High-Level Structure

```
Game Loop (60 FPS)
├── Input System
├── Update Systems
│   ├── Player Update
│   ├── Camera Update
│   ├── Enemy Update
│   ├── Projectile Update
│   ├── XP Orb Update
│   ├── Collision Detection
│   └── Spawn System
└── Render Systems
    ├── World Rendering (relative to camera)
    ├── Entity Rendering
    └── HUD Rendering
```

### State Machine

```
start → playing ⇄ levelUpMenu
  ↓
gameOver → start
```

## Components and Interfaces

### World and Camera System

**World Configuration:**
```javascript
const WORLD_WIDTH = 2000;
const WORLD_HEIGHT = 2000;
const CANVAS_WIDTH = 800;
const CANVAS_HEIGHT = 600;
```

**Camera Object:**
```javascript
camera = {
  x: 0,              // Camera world position X
  y: 0,              // Camera world position Y
  targetX: 0,        // Target position (player X)
  targetY: 0,        // Target position (player Y)
  shakeX: 0,         // Screen shake offset X
  shakeY: 0,         // Screen shake offset Y
  shakeDuration: 0,  // Frames remaining
  shakeIntensity: 0  // Shake magnitude
}
```

**Camera Update Logic:**
```javascript
// Smooth follow with lerp
camera.x += (camera.targetX - camera.x) * 0.1;
camera.y += (camera.targetY - camera.y) * 0.1;

// Clamp to world bounds
camera.x = Math.max(CANVAS_WIDTH/2, Math.min(WORLD_WIDTH - CANVAS_WIDTH/2, camera.x));
camera.y = Math.max(CANVAS_HEIGHT/2, Math.min(WORLD_HEIGHT - CANVAS_HEIGHT/2, camera.y));

// Apply screen shake
if (camera.shakeDuration > 0) {
  camera.shakeX = (Math.random() - 0.5) * camera.shakeIntensity;
  camera.shakeY = (Math.random() - 0.5) * camera.shakeIntensity;
  camera.shakeDuration--;
}
```

**World to Screen Conversion:**
```javascript
function worldToScreen(worldX, worldY) {
  return {
    x: worldX - camera.x + CANVAS_WIDTH/2 + camera.shakeX,
    y: worldY - camera.y + CANVAS_HEIGHT/2 + camera.shakeY
  };
}
```

### Player System

**Player Object:**
```javascript
player = {
  // Position and movement
  x: WORLD_WIDTH / 2,
  y: WORLD_HEIGHT / 2,
  vx: 0,
  vy: 0,
  acceleration: 0.4,
  friction: 0.85,
  maxSpeed: 3.0,
  radius: 14,
  
  // Combat stats
  maxHealth: 5,
  currentHealth: 5,
  damage: 1,
  attackCooldown: 45,
  attackTimer: 0,
  
  // Progression
  level: 1,
  xp: 0,
  xpToNextLevel: 100,
  pickupRadius: 50,
  
  // State
  invincibilityFrames: 0,
  facingAngle: 0,
  
  // Sprite
  img: new Image()
}
```

**Movement Update:**
```javascript
function updatePlayerMovement() {
  let ax = 0, ay = 0;
  
  // Input
  if (keys['w'] || keys['arrowup']) ay -= 1;
  if (keys['s'] || keys['arrowdown']) ay += 1;
  if (keys['a'] || keys['arrowleft']) ax -= 1;
  if (keys['d'] || keys['arrowright']) ax += 1;
  
  // Normalize diagonal
  if (ax !== 0 && ay !== 0) {
    const len = Math.sqrt(ax*ax + ay*ay);
    ax /= len;
    ay /= len;
  }
  
  // Apply acceleration
  player.vx += ax * player.acceleration;
  player.vy += ay * player.acceleration;
  
  // Apply friction
  player.vx *= player.friction;
  player.vy *= player.friction;
  
  // Clamp to max speed
  const speed = Math.sqrt(player.vx*player.vx + player.vy*player.vy);
  if (speed > player.maxSpeed) {
    player.vx = (player.vx / speed) * player.maxSpeed;
    player.vy = (player.vy / speed) * player.maxSpeed;
  }
  
  // Update position
  player.x += player.vx;
  player.y += player.vy;
  
  // Clamp to world
  player.x = Math.max(player.radius, Math.min(WORLD_WIDTH - player.radius, player.x));
  player.y = Math.max(player.radius, Math.min(WORLD_HEIGHT - player.radius, player.y));
}
```

### Enemy System

**Enemy Types:**
```javascript
const ENEMY_TYPES = {
  FODDER: {
    health: 2,
    speed: 0.8,
    damage: 1,
    radius: 12,
    color: '#e74c3c',
    xpValue: 1
  },
  RUNNER: {
    health: 3,
    speed: 1.5,
    damage: 1,
    radius: 10,
    color: '#f39c12',
    xpValue: 2
  },
  TANK: {
    health: 5,
    speed: 0.5,
    damage: 2,
    radius: 18,
    color: '#8e44ad',
    xpValue: 3
  }
};
```

**Enemy Object:**
```javascript
enemy = {
  x: number,
  y: number,
  vx: number,
  vy: number,
  type: 'FODDER' | 'RUNNER' | 'TANK',
  health: number,
  maxHealth: number,
  speed: number,
  damage: number,
  radius: number,
  color: string,
  xpValue: number
}
```

**Enemy AI Update:**
```javascript
function updateEnemy(enemy) {
  // Calculate direction to player
  const dx = player.x - enemy.x;
  const dy = player.y - enemy.y;
  const dist = Math.sqrt(dx*dx + dy*dy);
  
  if (dist > 0) {
    // Normalize and apply speed
    enemy.vx = (dx / dist) * enemy.speed;
    enemy.vy = (dy / dist) * enemy.speed;
  }
  
  // Update position
  enemy.x += enemy.vx;
  enemy.y += enemy.vy;
}
```

### Projectile System

**Projectile Object:**
```javascript
projectile = {
  x: number,
  y: number,
  vx: number,
  vy: number,
  speed: 6,
  radius: 4,
  damage: number,  // From player.damage
  lifetime: 120,   // Frames
  color: '#f39c12'
}
```

**Auto-Attack Logic:**
```javascript
function fireProjectile() {
  // Find nearest enemy
  let nearest = null;
  let minDist = Infinity;
  
  for (const enemy of enemies) {
    const dx = enemy.x - player.x;
    const dy = enemy.y - player.y;
    const dist = Math.sqrt(dx*dx + dy*dy);
    if (dist < minDist) {
      minDist = dist;
      nearest = enemy;
    }
  }
  
  if (!nearest) return;
  
  // Calculate direction
  const dx = nearest.x - player.x;
  const dy = nearest.y - player.y;
  const len = Math.sqrt(dx*dx + dy*dy);
  
  projectiles.push({
    x: player.x,
    y: player.y,
    vx: (dx / len) * 6,
    vy: (dy / len) * 6,
    speed: 6,
    radius: 4,
    damage: player.damage,
    lifetime: 120,
    color: '#f39c12'
  });
}
```

### XP System

**XP Orb Object:**
```javascript
xpOrb = {
  x: number,
  y: number,
  value: number,
  radius: 6,
  magnetRange: 100,
  color: '#00d4ff'
}
```

**XP Collection Logic:**
```javascript
function updateXPOrbs() {
  for (let i = xpOrbs.length - 1; i >= 0; i--) {
    const orb = xpOrbs[i];
    const dx = player.x - orb.x;
    const dy = player.y - orb.y;
    const dist = Math.sqrt(dx*dx + dy*dy);
    
    // Magnetize
    if (dist < orb.magnetRange && dist > 0) {
      const pullSpeed = 2;
      orb.x += (dx / dist) * pullSpeed;
      orb.y += (dy / dist) * pullSpeed;
    }
    
    // Collect
    if (dist < player.pickupRadius) {
      player.xp += orb.value;
      xpOrbs.splice(i, 1);
      
      // Check level up
      if (player.xp >= player.xpToNextLevel) {
        levelUp();
      }
    }
  }
}
```

### Upgrade System

**Upgrade Options:**
```javascript
const UPGRADES = [
  {
    name: 'Damage Up',
    description: '+1 Damage',
    apply: () => { player.damage += 1; }
  },
  {
    name: 'Attack Speed',
    description: '-5 Attack Cooldown',
    apply: () => { player.attackCooldown = Math.max(15, player.attackCooldown - 5); }
  },
  {
    name: 'Move Speed',
    description: '+0.5 Max Speed',
    apply: () => { player.maxSpeed += 0.5; }
  },
  {
    name: 'Max Health',
    description: '+1 Max Health & Heal',
    apply: () => { 
      player.maxHealth += 1;
      player.currentHealth = player.maxHealth;
    }
  },
  {
    name: 'Pickup Range',
    description: '+20 Pickup Radius',
    apply: () => { player.pickupRadius += 20; }
  }
];
```

**Level Up Flow:**
```javascript
function levelUp() {
  player.level++;
  player.xp -= player.xpToNextLevel;
  player.xpToNextLevel = Math.floor(player.xpToNextLevel * 1.2);
  
  // Generate 3 random upgrades
  const options = [];
  const available = [...UPGRADES];
  for (let i = 0; i < 3 && available.length > 0; i++) {
    const idx = Math.floor(Math.random() * available.length);
    options.push(available.splice(idx, 1)[0]);
  }
  
  // Show upgrade menu
  gameState = 'levelUpMenu';
  upgradeOptions = options;
}
```

### Collision System

**Circle Collision:**
```javascript
function circleCollision(x1, y1, r1, x2, y2, r2) {
  const dx = x2 - x1;
  const dy = y2 - y1;
  const dist = Math.sqrt(dx*dx + dy*dy);
  return dist < (r1 + r2);
}
```

**Player-Enemy Collision:**
```javascript
function checkPlayerEnemyCollisions() {
  if (player.invincibilityFrames > 0) return;
  
  for (const enemy of enemies) {
    if (circleCollision(player.x, player.y, player.radius, enemy.x, enemy.y, enemy.radius)) {
      // Damage player
      player.currentHealth -= enemy.damage;
      player.invincibilityFrames = 30;
      
      // Knockback
      const dx = player.x - enemy.x;
      const dy = player.y - enemy.y;
      const len = Math.sqrt(dx*dx + dy*dy);
      if (len > 0) {
        player.vx += (dx / len) * 5;
        player.vy += (dy / len) * 5;
      }
      
      // Screen shake
      camera.shakeDuration = 15;
      camera.shakeIntensity = 8;
      
      // Check game over
      if (player.currentHealth <= 0) {
        gameState = 'gameOver';
      }
      
      break;
    }
  }
}
```

### Spawn System

**Spawn Configuration:**
```javascript
const SPAWN_CONFIG = {
  baseInterval: 60,  // Frames
  minInterval: 20,
  
  // Time-based enemy distribution
  phases: [
    { time: 0, types: ['FODDER'], weight: [1.0] },
    { time: 60, types: ['FODDER', 'RUNNER'], weight: [0.7, 0.3] },
    { time: 120, types: ['FODDER', 'RUNNER', 'TANK'], weight: [0.5, 0.3, 0.2] }
  ]
};
```

**Spawn Logic:**
```javascript
function spawnEnemy() {
  // Pick edge
  const edge = Math.floor(Math.random() * 4);
  let x, y;
  
  switch(edge) {
    case 0: // Top
      x = Math.random() * WORLD_WIDTH;
      y = 0;
      break;
    case 1: // Right
      x = WORLD_WIDTH;
      y = Math.random() * WORLD_HEIGHT;
      break;
    case 2: // Bottom
      x = Math.random() * WORLD_WIDTH;
      y = WORLD_HEIGHT;
      break;
    case 3: // Left
      x = 0;
      y = Math.random() * WORLD_HEIGHT;
      break;
  }
  
  // Select type based on time
  const type = selectEnemyType(elapsedTime);
  const template = ENEMY_TYPES[type];
  
  enemies.push({
    x, y,
    vx: 0, vy: 0,
    type,
    health: template.health,
    maxHealth: template.health,
    speed: template.speed,
    damage: template.damage,
    radius: template.radius,
    color: template.color,
    xpValue: template.xpValue
  });
}
```

## Data Models

### Game State
```javascript
let gameState = 'start'; // 'start' | 'playing' | 'levelUpMenu' | 'gameOver'
let score = 0;
let elapsedTime = 0;
let frameCount = 0;
```

### Entity Arrays
```javascript
const enemies = [];
const projectiles = [];
const xpOrbs = [];
```

### Input State
```javascript
const keys = {};
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Camera Properties

**Property 1: Camera bounds clamping**
*For any* camera position, the camera coordinates should never allow viewing outside the world boundaries
**Validates: Requirements 1.4**

**Property 2: Camera smooth follow**
*For any* player position change, the camera should move toward the player using lerp interpolation
**Validates: Requirements 1.2**

### Movement Properties

**Property 3: Diagonal speed normalization**
*For any* diagonal input, the resulting velocity magnitude should equal straight-line movement speed
**Validates: Requirements 2.4**

**Property 4: Velocity clamping**
*For any* frame, player velocity magnitude should not exceed maxSpeed
**Validates: Requirements 2.3**

**Property 5: World boundary clamping**
*For any* player position update, the player should remain within world boundaries
**Validates: Requirements 2.5**

### Combat Properties

**Property 6: Auto-attack targeting**
*For any* attack when enemies exist, the projectile should fire toward the nearest enemy
**Validates: Requirements 3.2**

**Property 7: Invincibility frame protection**
*For any* damage event during invincibility frames, player health should not decrease
**Validates: Requirements 4.3**

**Property 8: Knockback application**
*For any* damage event, player velocity should be modified away from the damage source
**Validates: Requirements 4.4**

### Enemy Properties

**Property 9: Enemy pursuit behavior**
*For any* enemy update, the enemy velocity should point toward the player position
**Validates: Requirements 5.2**

**Property 10: Enemy death spawns XP**
*For any* enemy with health reaching zero, an XP orb should spawn at the enemy location
**Validates: Requirements 5.5**

### Collision Properties

**Property 11: Circle collision accuracy**
*For any* two entities, collision should be detected when distance is less than combined radii
**Validates: Requirements 15.4**

**Property 12: Projectile-enemy collision**
*For any* projectile hitting an enemy, the enemy health should decrease by projectile damage
**Validates: Requirements 7.3**

### XP Properties

**Property 13: XP collection radius**
*For any* XP orb within pickup radius, the orb should be collected and removed
**Validates: Requirements 8.2**

**Property 14: Level up threshold**
*For any* XP gain that reaches threshold, player level should increase by 1
**Validates: Requirements 9.1**

### Upgrade Properties

**Property 15: Upgrade application**
*For any* selected upgrade, the corresponding player stat should be modified
**Validates: Requirements 10.3**

**Property 16: Game pause during upgrade**
*For any* upgrade menu state, gameplay updates should be paused
**Validates: Requirements 10.1**

## Error Handling

### Collision Edge Cases
- Handle zero-distance collisions (entities at same position)
- Prevent division by zero in normalization
- Validate entity arrays before iteration

### Camera Edge Cases
- Handle player at world corners
- Prevent camera jitter at boundaries
- Validate world-to-screen conversions

### Spawn Edge Cases
- Prevent spawning outside world
- Handle empty enemy type arrays
- Validate spawn timer values

## Testing Strategy

### Unit Testing
- Camera clamping logic
- Vector normalization
- Collision detection
- XP threshold calculations
- Upgrade stat modifications

### Property-Based Testing
Using **fast-check** for JavaScript:
- Generate random player positions and verify camera bounds
- Generate random velocities and verify speed clamping
- Generate random entity positions and verify collision detection
- Generate random XP values and verify level-up logic

### Integration Testing
- Full gameplay loop (spawn → attack → collect → level up)
- State transitions (start → playing → gameOver)
- Camera follow during movement
- Upgrade selection and application

## Implementation Notes

### Performance Considerations
- Limit entity counts (enemies, projectiles, XP orbs)
- Use spatial partitioning for collision detection if needed
- Optimize rendering with culling (only draw visible entities)
- Cache frequently calculated values (distances, angles)

### Rendering Order
1. Background/world
2. XP orbs
3. Enemies
4. Player
5. Projectiles
6. HUD

### Future Extensibility
- Weapon system (different attack patterns)
- More enemy types and behaviors
- Boss encounters
- Permanent upgrades (meta-progression)
- Multiple characters
- Sound effects and music
