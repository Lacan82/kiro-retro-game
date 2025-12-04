# Design Document

## Overview

This design document outlines the implementation of visual effects, score persistence, and movement refinements for Kiro Arena. The enhancements maintain the existing single-file architecture while adding particle systems, local storage integration, and improved physics for player movement. All features are designed to integrate seamlessly with the current game loop and entity management systems.

## Architecture

### High-Level Structure

The enhancements follow the existing architecture pattern:
- **Particle System**: New array-based entity management for visual effects (trails, explosions, sparkles, confetti)
- **Storage Layer**: Browser Local Storage API integration for score persistence
- **Movement System**: Modified player physics with acceleration/deceleration curves
- **Rendering Pipeline**: Extended draw functions for particle effects with alpha blending

### Integration Points

1. **Game Loop Integration**: Particle updates occur in the `update()` function alongside existing entity updates
2. **Rendering Integration**: Particle rendering happens in the `draw()` function with proper z-ordering
3. **Event Triggers**: Particle spawning triggered by game events (movement, collisions, pickups, score milestones)
4. **Storage Integration**: Score read/write operations at game start, game over, and high score events

## Components and Interfaces

### Particle System

**Particle Base Structure:**
```javascript
{
  x: number,           // Position X
  y: number,           // Position Y
  vx: number,          // Velocity X
  vy: number,          // Velocity Y
  size: number,        // Particle size
  opacity: number,     // Current opacity (0-1)
  lifetime: number,    // Remaining frames
  maxLifetime: number, // Total lifetime for fade calculations
  type: string,        // 'trail', 'explosion', 'sparkle', 'confetti'
  color: string,       // CSS color string
  rotation: number     // For confetti (radians)
}
```

**Particle Arrays:**
- `particles = []` - Single unified array for all particle types
- Particles are filtered by type during rendering if needed
- Automatic cleanup when `lifetime <= 0`

**Particle Management Functions:**
```javascript
function spawnTrailParticle(x, y)
function spawnExplosion(x, y)
function spawnSparkles(x, y)
function spawnConfetti()
function updateParticles()
function drawParticles()
```

### Storage System

**Storage Interface:**
```javascript
function saveHighScore(score)
function loadHighScore() // Returns number, defaults to 0
function checkAndUpdateHighScore(currentScore) // Returns boolean (isNewHighScore)
```

**Storage Key:**
- `kiro-arena-highscore` - LocalStorage key for high score persistence

**High Score State:**
```javascript
let highScore = 0; // Loaded at game initialization
let isNewHighScore = false; // Flag for confetti trigger
```

### Movement System

**Modified Player Physics:**
```javascript
player = {
  // ... existing properties
  acceleration: 0.4,    // Acceleration rate (reduced from implicit 2.8)
  maxSpeed: 2.0,        // Maximum velocity magnitude (reduced from 2.8)
  friction: 0.85        // Deceleration rate (reduced from 0.9)
}
```

**Movement Update Logic:**
- Apply acceleration based on input direction
- Clamp velocity to maxSpeed
- Apply friction when no input
- Smooth position updates without large jumps

## Data Models

### Particle Types

**Trail Particle:**
- Spawned every 2-3 frames when player is moving
- Small size (3-5 pixels)
- Purple/blue color matching Kiro brand
- Fades over 20-30 frames
- No velocity (stationary at spawn point)

**Explosion Particle:**
- 8-12 particles spawned radially on collision
- Medium size (4-8 pixels)
- Red/orange/yellow colors
- Radiates outward with decreasing velocity
- Fades over 30-40 frames

**Sparkle Particle:**
- 6-10 particles spawned on power-up collection
- Small size (3-6 pixels)
- Color matches power-up type
- Random trajectories with slight upward bias
- Rotates during animation
- Fades over 40-50 frames

**Confetti Particle:**
- 30-50 particles spawned across screen on new high score
- Rectangular shape (4x8 pixels)
- Random bright colors (purple, gold, cyan, pink)
- Falls with gravity simulation
- Rotates continuously
- Fades over 180-240 frames

### Storage Schema

**LocalStorage Entry:**
```javascript
{
  key: "kiro-arena-highscore",
  value: "12345" // String representation of integer score
}
```

## 
Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Score Persistence Properties

**Property 1: High score persistence**
*For any* game session that ends with a score, querying local storage immediately after should return that score if it exceeds the previous high score
**Validates: Requirements 1.1, 1.3**

**Property 2: High score initialization**
*For any* game load when local storage is empty, the displayed high score should equal zero
**Validates: Requirements 1.4**

**Property 3: High score retrieval**
*For any* value stored in local storage under the high score key, loading the game should display that exact value on the start screen
**Validates: Requirements 1.2**

**Property 4: Score display completeness**
*For any* game state where gameState equals 'playing', the rendered UI should contain both the current score and high score values
**Validates: Requirements 1.5**

### Trail Particle Properties

**Property 5: Trail spawning during movement**
*For any* frame where player velocity magnitude is greater than zero, trail particles should be added to the particle array
**Validates: Requirements 2.1**

**Property 6: Trail particle stationarity**
*For any* trail particle after creation, its position coordinates should remain unchanged across subsequent frames
**Validates: Requirements 2.5**

### Particle Lifecycle Properties

**Property 7: Particle opacity decay**
*For any* particle with a positive lifetime, its opacity should decrease monotonically over time
**Validates: Requirements 2.2, 2.4, 3.4, 4.4**

**Property 8: Particle cleanup**
*For any* particle with lifetime less than or equal to zero, it should be removed from the particle array
**Validates: Requirements 2.3, 3.3, 4.3**

**Property 9: Spatial particle cleanup**
*For any* confetti particle with y-coordinate greater than canvas height, it should be removed from the particle array
**Validates: Requirements 5.5**

### Explosion Properties

**Property 10: Explosion spawning on collision**
*For any* collision event between the Kiro Character and an enemy, explosion particles should be added to the particle array at the collision coordinates
**Validates: Requirements 3.1**

**Property 11: Explosion particle radiation**
*For any* explosion effect, all spawned particles should have velocity vectors pointing outward from the spawn center
**Validates: Requirements 3.2**

### Sparkle Properties

**Property 12: Sparkle spawning on pickup**
*For any* power-up collection event, sparkle particles should be added to the particle array at the power-up coordinates
**Validates: Requirements 4.1**

**Property 13: Sparkle trajectory variation**
*For any* sparkle effect, the spawned particles should have at least two distinct velocity vectors
**Validates: Requirements 4.2**

### Confetti Properties

**Property 14: Confetti spawning on high score**
*For any* frame where current score exceeds high score for the first time, confetti particles should be spawned
**Validates: Requirements 5.1**

**Property 15: Confetti distribution**
*For any* confetti effect, particles should be spawned with x-coordinates distributed across the canvas width
**Validates: Requirements 5.2**

**Property 16: Confetti property variation**
*For any* confetti effect, the spawned particles should have at least three distinct colors
**Validates: Requirements 5.3**

**Property 17: Confetti gravity simulation**
*For any* confetti particle across consecutive frames, its y-velocity should increase (simulating downward acceleration)
**Validates: Requirements 5.4**

### Movement Properties

**Property 18: Gradual acceleration**
*For any* frame with active movement input, the change in velocity should be bounded by the acceleration constant (no instant jumps to max speed)
**Validates: Requirements 6.1, 6.4**

**Property 19: Velocity deceleration**
*For any* frame without movement input where velocity is non-zero, the velocity magnitude should decrease
**Validates: Requirements 6.2**

**Property 20: Velocity capping**
*For any* frame, the player velocity magnitude should not exceed the maxSpeed constant
**Validates: Requirements 6.3**

## Error Handling

### Local Storage Errors

**Storage Unavailable:**
- Gracefully degrade if localStorage is blocked or unavailable
- Default to in-memory high score tracking for the session
- Log warning to console but continue gameplay

**Storage Quota Exceeded:**
- Unlikely with single integer value, but handle gracefully
- Attempt to clear old data if present
- Fall back to session-only tracking

**Invalid Data:**
- Validate retrieved high score is a valid number
- Default to 0 if corrupted or non-numeric
- Sanitize before parsing with `parseInt(value, 10)`

### Particle System Errors

**Memory Management:**
- Limit total particle count to prevent performance degradation
- Maximum 500 particles active simultaneously
- Prioritize newer particles, remove oldest if limit reached

**Invalid Particle Data:**
- Validate particle properties before rendering
- Skip rendering particles with NaN or undefined coordinates
- Remove malformed particles from array

**Canvas Context Loss:**
- Rare but possible in some browsers
- Detect context loss and attempt recovery
- Gracefully skip particle rendering if context unavailable

### Movement System Errors

**NaN Velocity:**
- Validate velocity calculations don't produce NaN
- Reset velocity to zero if invalid
- Log error for debugging

**Boundary Violations:**
- Clamp player position to canvas bounds
- Prevent tunneling through walls at high speeds
- Ensure collision detection works at all velocities

## Testing Strategy

### Unit Testing

We will use minimal unit tests focused on critical logic:

**Storage Functions:**
- Test `saveHighScore()` writes correct value to localStorage
- Test `loadHighScore()` returns 0 when storage is empty
- Test `loadHighScore()` returns stored value when present
- Test `checkAndUpdateHighScore()` returns true only when new high score achieved

**Particle Spawn Functions:**
- Test each spawn function creates particles with correct type
- Test explosion particles have outward velocity vectors
- Test confetti particles have varied colors

**Movement Physics:**
- Test velocity clamping at maxSpeed
- Test acceleration doesn't exceed bounds
- Test friction reduces velocity over time

### Property-Based Testing

We will use **fast-check** (JavaScript property-based testing library) to verify universal properties.

**Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with format: `**Feature: game-enhancements, Property {number}: {property_text}**`
- Tests co-located with implementation in index.html or separate test file

**Property Test Coverage:**

All 20 correctness properties will be implemented as property-based tests:

1. **Storage Properties (1-4):** Generate random scores and storage states
2. **Trail Properties (5-6):** Generate random player positions and velocities
3. **Lifecycle Properties (7-9):** Generate random particle states and lifetimes
4. **Explosion Properties (10-11):** Generate random collision coordinates
5. **Sparkle Properties (12-13):** Generate random power-up positions
6. **Confetti Properties (14-17):** Generate random score scenarios and particle states
7. **Movement Properties (18-20):** Generate random input states and velocities

**Test Execution:**
- Properties tested after implementation of each feature
- Failures indicate bugs in implementation, not test issues
- Tests run in browser console or via test runner

### Integration Testing

**End-to-End Scenarios:**
- Play complete game session and verify score persistence
- Trigger all particle effects and verify visual output
- Test movement with various input patterns
- Verify high score celebration triggers correctly

**Performance Testing:**
- Monitor frame rate with maximum particle count
- Verify 60 FPS maintained with 500 particles
- Test localStorage operations don't block rendering

## Implementation Notes

### Rendering Order (Z-Index)

Particles should render in this order (back to front):
1. Trail particles (behind player)
2. Player sprite
3. Explosion particles (on top of player/enemies)
4. Sparkle particles (on top of everything at pickup point)
5. Confetti particles (overlay effect)

### Performance Considerations

**Particle Pooling:**
- Consider object pooling if garbage collection becomes issue
- Reuse particle objects instead of creating new ones
- Monitor performance with browser DevTools

**Batch Rendering:**
- Group particles by type for efficient rendering
- Minimize context state changes
- Use single fillStyle per particle type where possible

**Update Optimization:**
- Use reverse iteration for array cleanup (splice during iteration)
- Early exit for particles outside viewport
- Cache frequently accessed values (canvas dimensions)

### Browser Compatibility

**LocalStorage:**
- Supported in all modern browsers
- Check for availability before use: `if (typeof(Storage) !== "undefined")`
- Graceful degradation for private browsing modes

**Canvas Features:**
- All particle effects use basic 2D context features
- No WebGL or advanced APIs required
- Compatible with Chrome, Firefox, Safari, Edge

**RequestAnimationFrame:**
- Already used in existing game loop
- No changes needed for particle system integration
