# Implementation Plan - Arena Survivor

- [x] 1. Set up project structure and core game loop


  - Create index.html with canvas element (800x600)
  - Set up game constants (WORLD_WIDTH: 2000, WORLD_HEIGHT: 2000, CANVAS_WIDTH: 800, CANVAS_HEIGHT: 600)
  - Implement 60 FPS game loop using requestAnimationFrame
  - Create game state machine ('start', 'playing', 'levelUpMenu', 'gameOver')
  - Set up input handling for keyboard (WASD, Arrow keys, SPACE, R, 1-3)
  - Load kiro-logo.png as player sprite
  - _Requirements: 13.1, 13.2_

- [x] 2. Implement camera system

  - [x] 2.1 Create camera object with position, target, and shake properties




    - Initialize camera at world center
    - Add smooth follow variables (lerp factor 0.1)
    - Add screen shake properties (duration, intensity, offset)
    - _Requirements: 1.1, 1.2_
  
  - [x] 2.2 Implement camera update logic


    - Calculate target position from player position
    - Apply lerp interpolation for smooth follow
    - Clamp camera to world boundaries
    - Update screen shake if active
    - _Requirements: 1.2, 1.3, 1.4_
  
  - [x] 2.3 Create world-to-screen coordinate conversion



    - Implement worldToScreen(x, y) function
    - Apply camera offset and canvas centering
    - Include screen shake offset
    - _Requirements: 1.5_

- [x] 3. Implement player movement system

  - [x] 3.1 Create player object with physics properties

    - Initialize position at world center
    - Set up velocity (vx, vy) and physics constants
    - Configure acceleration (0.4), friction (0.85), maxSpeed (3.0)
    - Set player radius (14) for collision
    - _Requirements: 2.1, 2.2, 2.3_
  
  - [x] 3.2 Implement movement input handling

    - Read WASD and arrow key states
    - Calculate input direction vector
    - Normalize diagonal movement
    - _Requirements: 2.4_
  
  - [x] 3.3 Implement physics-based movement

    - Apply acceleration based on input
    - Apply friction each frame
    - Clamp velocity to maxSpeed
    - Update player position
    - Clamp position to world boundaries
    - _Requirements: 2.1, 2.2, 2.3, 2.5_

- [x] 4. Implement player combat system

  - [x] 4.1 Create projectile system

    - Define projectile object structure
    - Initialize projectiles array
    - Set projectile properties (speed: 6, radius: 4, lifetime: 120)
    - _Requirements: 3.4_
  
  - [x] 4.2 Implement auto-attack logic

    - Add attack timer to player
    - Find nearest enemy on attack
    - Calculate direction to target
    - Fire projectile toward target
    - Skip if no enemies exist
    - _Requirements: 3.1, 3.2, 3.3_
  
  - [x] 4.3 Implement projectile updates

    - Move projectiles based on velocity
    - Decrease lifetime each frame
    - Remove expired or out-of-bounds projectiles
    - _Requirements: 3.4, 3.5_

- [x] 5. Implement enemy system

  - [x] 5.1 Define enemy types

    - Create ENEMY_TYPES configuration (FODDER, RUNNER, TANK)
    - Set stats for each type (health, speed, damage, radius, color, xpValue)
    - _Requirements: 5.1, 5.2_
  
  - [x] 5.2 Implement enemy AI

    - Calculate direction vector from enemy to player
    - Normalize direction and apply speed
    - Update enemy position
    - _Requirements: 5.1, 5.2, 5.3_
  
  - [x] 5.3 Implement enemy spawning

    - Create spawn timer system
    - Select random world edge for spawn
    - Pick random position along edge
    - Select enemy type based on elapsed time
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_

- [x] 6. Implement collision detection

  - [x] 6.1 Create circle collision function

    - Implement circleCollision(x1, y1, r1, x2, y2, r2)
    - Calculate distance between centers
    - Return true if distance < combined radii
    - _Requirements: 15.1, 15.2, 15.4_
  
  - [x] 6.2 Implement player-enemy collision

    - Check collision for each enemy
    - Skip if player has invincibility frames
    - Apply damage to player
    - Activate invincibility frames (30 frames)
    - Apply knockback velocity
    - Trigger screen shake
    - Check for game over
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 11.1_
  
  - [x] 6.3 Implement projectile-enemy collision

    - Check each projectile against all enemies
    - Apply damage to enemy on hit
    - Remove projectile on hit
    - Check if enemy health reaches zero
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_

- [x] 7. Implement XP and collection system

  - [x] 7.1 Create XP orb system

    - Define XP orb object structure
    - Initialize xpOrbs array
    - Set orb properties (value, radius, magnetRange)
    - _Requirements: 8.1_
  
  - [x] 7.2 Implement XP orb spawning

    - Spawn orb at enemy death position
    - Set XP value based on enemy type
    - _Requirements: 8.1, 5.5_
  
  - [x] 7.3 Implement XP magnetization

    - Calculate distance from player to orb
    - Move orb toward player if within magnetRange
    - _Requirements: 8.3_
  
  - [x] 7.4 Implement XP collection

    - Check distance to player
    - Collect if within pickup radius
    - Add XP value to player
    - Remove orb from array
    - _Requirements: 8.2, 8.4, 8.5_

- [x] 8. Implement leveling system

  - [x] 8.1 Create level-up logic

    - Check if XP >= xpToNextLevel
    - Increase player level
    - Subtract threshold from current XP
    - Increase xpToNextLevel by 20%
    - _Requirements: 9.1, 9.2, 9.3_
  
  - [x] 8.2 Trigger upgrade menu

    - Pause game state
    - Generate 2-3 random upgrade options
    - Display upgrade menu
    - _Requirements: 9.4, 9.5_

- [x] 9. Implement upgrade system

  - [x] 9.1 Define upgrade options

    - Create UPGRADES array with options
    - Damage Up (+1 damage)
    - Attack Speed (-5 cooldown)
    - Move Speed (+0.5 maxSpeed)
    - Max Health (+1 maxHealth, full heal)
    - Pickup Range (+20 pickupRadius)
    - _Requirements: 10.2_
  
  - [x] 9.2 Implement upgrade selection UI

    - Display upgrade options on screen
    - Show upgrade name and description
    - Handle keyboard input (1, 2, 3)
    - Handle mouse click selection
    - _Requirements: 10.2, 10.3_
  

  - [x] 9.3 Apply selected upgrade

    - Execute upgrade apply function
    - Update player stats
    - Close menu and resume game
    - _Requirements: 10.3, 10.4_

- [x] 10. Implement visual effects

  - [x] 10.1 Implement screen shake

    - Trigger on player damage
    - Set shake duration and intensity
    - Apply random offset to camera
    - Decrease duration each frame
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.5_
  
  - [x] 10.2 Implement invincibility flash

    - Flash player sprite during invincibility frames
    - Alternate alpha or color tint
    - _Requirements: 4.5_

- [x] 11. Implement HUD and UI

  - [x] 11.1 Create health display

    - Draw hearts or health bar
    - Show current health / max health
    - _Requirements: 12.1_
  
  - [x] 11.2 Create XP bar

    - Draw progress bar at bottom or top
    - Show current XP / XP to next level
    - Fill bar proportionally
    - _Requirements: 12.2_
  
  - [x] 11.3 Create level and score display

    - Display "Lv. X" in corner
    - Display score in top-left
    - _Requirements: 12.3, 12.4_
  
  - [x] 11.4 Create time display

    - Track elapsed time in seconds
    - Format as MM:SS
    - Display in HUD
    - _Requirements: 12.5, 14.2_

- [x] 12. Implement game states

  - [x] 12.1 Create start screen

    - Display title "Arena Survivor"
    - Show controls (WASD/Arrows to move)
    - Show "Press SPACE or click to start"
    - Handle start input
    - _Requirements: 13.1, 13.2_
  
  - [x] 12.2 Implement playing state

    - Update all game systems
    - Render world and entities
    - Check for game over condition
    - _Requirements: 13.3_
  
  - [x] 12.3 Create game over screen

    - Display "Game Over"
    - Show final score
    - Show survival time
    - Show "Press R or click to restart"
    - Handle restart input
    - _Requirements: 13.4, 13.5, 14.3, 14.4_

- [x] 13. Implement score and time tracking


  - [x] 13.1 Track score





    - Increase score on enemy death
    - Display score in HUD
    - Show final score on game over
    - _Requirements: 14.1, 14.3_
  



  - [x] 13.2 Track survival time


    - Increment time each second
    - Format as MM:SS
    - Display in HUD and game over screen
    - _Requirements: 14.2, 14.4, 14.5_

- [x] 14. Implement difficulty scaling

  - [x] 14.1 Create time-based spawn scaling

    - Decrease spawn interval over time
    - Increase enemies per spawn
    - _Requirements: 6.3_
  
  - [x] 14.2 Create enemy type progression

    - 0-60s: Mostly FODDER
    - 60-120s: Mix FODDER + RUNNER
    - 120s+: Add TANK enemies
    - _Requirements: 6.4, 6.5_

- [x] 15. Polish and optimization


  - [x] 15.1 Optimize rendering


    - Implement viewport culling (only draw visible entities)
    - Cache frequently used calculations
    - Optimize collision detection with spatial partitioning if needed
  

  - [x] 15.2 Add visual polish

    - Enemy death particles
    - Projectile hit effects
    - XP collection sparkles
    - Level up celebration effect
  
  - [x] 15.3 Balance tuning


    - Adjust enemy spawn rates
    - Fine-tune player movement feel
    - Balance upgrade power levels
    - Test difficulty curve


- [x] 16. Final testing and bug fixes


  - Test all game states and transitions
  - Verify collision detection accuracy
  - Test camera bounds at world edges
  - Verify XP and leveling calculations
  - Test upgrade selection and application
  - Ensure game over and restart work correctly
  - _Requirements: All_
