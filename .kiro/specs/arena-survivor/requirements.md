# Requirements Document - Arena Survivor

## Introduction

Arena Survivor is a retro-style survivors-like game featuring a top-down 2D arena with camera follow mechanics, auto-attacking combat, XP-based progression, and upgrade selection. The game emphasizes smooth movement, responsive controls, and a satisfying gameplay loop of survival, leveling, and power progression.

## Glossary

- **Game System**: The Arena Survivor browser-based survival game
- **Player Character**: The user-controlled entity represented by kiro-logo.png
- **World**: The full 2000x2000 pixel game arena
- **Canvas**: The visible 800x600 pixel viewport
- **Camera**: The viewport system that follows the player through the world
- **Enemy**: AI-controlled hostile entities that pursue the player
- **Projectile**: Auto-fired attacks from the player toward enemies
- **XP Orb**: Collectible experience points dropped by defeated enemies
- **Level Up**: Progression event that triggers upgrade selection
- **Upgrade Menu**: Pause state where player selects power-ups
- **Invincibility Frames**: Temporary damage immunity after being hit
- **Knockback**: Force applied to player when damaged
- **Screen Shake**: Visual feedback effect for impacts
- **Pickup Radius**: Distance at which XP orbs are auto-collected
- **Magnetize**: XP orbs moving toward player when in range

## Requirements

### Requirement 1: World and Camera System

**User Story:** As a player, I want to explore a large arena with a smooth-following camera, so that I can navigate the world while maintaining clear visibility of my surroundings.

#### Acceptance Criteria

1. WHEN the game initializes THEN the Game System SHALL create a world of 2000x2000 pixels with a canvas viewport of 800x600 pixels
2. WHEN the player moves THEN the camera SHALL smoothly follow using lerp interpolation with factor 0.1
3. WHEN the camera calculates position THEN the Game System SHALL center the camera on the player position
4. WHEN the camera reaches world boundaries THEN the Game System SHALL clamp camera position to prevent showing areas outside the world
5. WHILE rendering entities THEN the Game System SHALL calculate screen positions relative to camera offset

### Requirement 2: Player Movement and Physics

**User Story:** As a player, I want responsive movement with smooth acceleration and friction, so that I have precise control over my character's position and momentum.

#### Acceptance Criteria

1. WHEN movement keys are pressed THEN the Game System SHALL apply acceleration of 0.4 to player velocity in the input direction
2. WHEN no movement input is active THEN the Game System SHALL apply friction of 0.85 to player velocity each frame
3. WHEN player velocity is calculated THEN the Game System SHALL clamp maximum speed to 3.0 pixels per frame
4. WHEN diagonal movement occurs THEN the Game System SHALL normalize the direction vector to prevent faster diagonal speed
5. WHEN player position updates THEN the Game System SHALL clamp position to world boundaries with margin

### Requirement 3: Player Combat System

**User Story:** As a player, I want automatic attacks that target nearby enemies, so that I can focus on movement and survival while dealing damage.

#### Acceptance Criteria

1. WHEN attack cooldown reaches zero THEN the Game System SHALL fire a projectile toward the nearest enemy
2. WHEN a projectile is created THEN the Game System SHALL calculate direction from player to target enemy
3. WHEN no enemies exist THEN the Game System SHALL skip projectile firing
4. WHEN a projectile updates THEN the Game System SHALL move it at 5-7 pixels per frame in its direction
5. WHEN a projectile exceeds lifetime or world bounds THEN the Game System SHALL remove it from the game

### Requirement 4: Player Damage and Defense

**User Story:** As a player, I want invincibility frames and knockback when hit, so that I have time to react and reposition after taking damage.

#### Acceptance Criteria

1. WHEN the player collides with an enemy THEN the Game System SHALL reduce player health by enemy damage value
2. WHEN the player takes damage THEN the Game System SHALL activate invincibility frames for 30 frames
3. WHILE invincibility frames are active THEN the Game System SHALL ignore additional damage from enemies
4. WHEN the player takes damage THEN the Game System SHALL apply knockback velocity away from the enemy
5. WHILE invincibility frames are active THEN the Game System SHALL flash the player sprite for visual feedback

### Requirement 5: Enemy Behavior and AI

**User Story:** As a player, I want enemies that pursue me with different behaviors, so that combat remains challenging and varied.

#### Acceptance Criteria

1. WHEN an enemy updates THEN the Game System SHALL calculate direction vector from enemy to player position
2. WHEN enemy direction is calculated THEN the Game System SHALL normalize the vector and apply enemy speed
3. WHEN enemy position updates THEN the Game System SHALL move enemy toward player at its speed value
4. WHEN an enemy collides with player THEN the Game System SHALL apply damage based on enemy type
5. WHEN an enemy health reaches zero THEN the Game System SHALL remove enemy and spawn XP orb at its location

### Requirement 6: Enemy Spawning System

**User Story:** As a player, I want enemies to spawn at increasing rates and difficulty, so that the game becomes progressively more challenging.

#### Acceptance Criteria

1. WHEN spawn timer reaches zero THEN the Game System SHALL spawn an enemy at a random world edge position
2. WHEN selecting spawn position THEN the Game System SHALL choose random edge (top, bottom, left, right) and random position along that edge
3. WHEN elapsed time increases THEN the Game System SHALL decrease spawn interval or increase enemies per spawn
4. WHEN time is 0-60 seconds THEN the Game System SHALL spawn mostly Type 1 (Fodder) enemies
5. WHEN time exceeds 120 seconds THEN the Game System SHALL include Type 3 (Tank) enemies in spawn pool

### Requirement 7: Projectile Collision System

**User Story:** As a player, I want my projectiles to damage enemies on contact, so that I can defeat enemies and progress.

#### Acceptance Criteria

1. WHEN a projectile updates THEN the Game System SHALL check collision with all enemies using circle-based detection
2. WHEN projectile distance to enemy is less than combined radii THEN the Game System SHALL register a hit
3. WHEN a hit occurs THEN the Game System SHALL reduce enemy health by projectile damage value
4. WHEN a hit occurs THEN the Game System SHALL remove the projectile from the game
5. WHEN enemy health reaches zero from projectile damage THEN the Game System SHALL trigger enemy death

### Requirement 8: XP and Collection System

**User Story:** As a player, I want to collect XP orbs that drop from enemies, so that I can level up and gain power.

#### Acceptance Criteria

1. WHEN an enemy dies THEN the Game System SHALL spawn an XP orb at the enemy's world position
2. WHEN player distance to XP orb is less than pickup radius THEN the Game System SHALL auto-collect the orb
3. WHEN an XP orb is within magnetize range THEN the Game System SHALL move the orb toward player position each frame
4. WHEN an XP orb is collected THEN the Game System SHALL add its XP value to player current XP
5. WHEN an XP orb is collected THEN the Game System SHALL remove it from the game

### Requirement 9: Leveling and Progression

**User Story:** As a player, I want to level up when I gain enough XP, so that I can select upgrades and become stronger.

#### Acceptance Criteria

1. WHEN player XP reaches XP threshold THEN the Game System SHALL increase player level by 1
2. WHEN player levels up THEN the Game System SHALL subtract XP threshold from current XP
3. WHEN player levels up THEN the Game System SHALL increase XP threshold for next level by 20%
4. WHEN player levels up THEN the Game System SHALL pause game and display upgrade selection menu
5. WHEN player levels up THEN the Game System SHALL generate 2-3 random upgrade options

### Requirement 10: Upgrade Selection System

**User Story:** As a player, I want to choose from random upgrades when I level up, so that I can customize my build and playstyle.

#### Acceptance Criteria

1. WHEN upgrade menu opens THEN the Game System SHALL pause all gameplay updates
2. WHEN upgrade menu displays THEN the Game System SHALL show 2-3 random upgrade options
3. WHEN player selects upgrade with keyboard or mouse THEN the Game System SHALL apply the upgrade to player stats
4. WHEN upgrade is applied THEN the Game System SHALL close menu and resume playing state
5. WHEN upgrade menu is active THEN the Game System SHALL prevent player movement and combat updates

### Requirement 11: Screen Shake Effects

**User Story:** As a player, I want visual feedback through screen shake, so that impacts feel more satisfying and noticeable.

#### Acceptance Criteria

1. WHEN player takes damage THEN the Game System SHALL trigger screen shake with intensity 8 for 15 frames
2. WHEN screen shake is active THEN the Game System SHALL add random offset to camera position
3. WHEN screen shake duration decreases THEN the Game System SHALL reduce shake intensity proportionally
4. WHEN screen shake duration reaches zero THEN the Game System SHALL reset camera offset to normal
5. WHEN big hits occur THEN the Game System SHALL trigger screen shake with appropriate intensity

### Requirement 12: HUD and UI Display

**User Story:** As a player, I want clear UI showing my health, XP, level, score, and time, so that I can track my progress and status.

#### Acceptance Criteria

1. WHEN game is playing THEN the Game System SHALL display player health as hearts or bar
2. WHEN game is playing THEN the Game System SHALL display XP bar showing current XP / XP to next level
3. WHEN game is playing THEN the Game System SHALL display current level as "Lv. X"
4. WHEN game is playing THEN the Game System SHALL display score in top-left corner
5. WHEN game is playing THEN the Game System SHALL display survival time in MM:SS format

### Requirement 13: Game State Management

**User Story:** As a player, I want clear game states for starting, playing, and game over, so that I understand the game flow.

#### Acceptance Criteria

1. WHEN game initializes THEN the Game System SHALL enter start state and display title screen
2. WHEN player presses SPACE or clicks in start state THEN the Game System SHALL transition to playing state
3. WHEN player health reaches zero THEN the Game System SHALL transition to gameOver state
4. WHEN in gameOver state THEN the Game System SHALL display final score and survival time
5. WHEN player presses R or clicks in gameOver state THEN the Game System SHALL reset and return to start state

### Requirement 14: Score and Time Tracking

**User Story:** As a player, I want my score and survival time tracked, so that I can measure my performance.

#### Acceptance Criteria

1. WHEN an enemy is defeated THEN the Game System SHALL increase score by 1 or more points
2. WHEN game is playing THEN the Game System SHALL track elapsed time in seconds
3. WHEN game ends THEN the Game System SHALL display final score on game over screen
4. WHEN game ends THEN the Game System SHALL display survival time in MM:SS format
5. WHILE game is playing THEN the Game System SHALL update time display each second

### Requirement 15: Collision Detection System

**User Story:** As a player, I want accurate collision detection, so that hits feel fair and responsive.

#### Acceptance Criteria

1. WHEN checking player-enemy collision THEN the Game System SHALL use circle-based detection with player radius and enemy radius
2. WHEN checking projectile-enemy collision THEN the Game System SHALL use circle-based detection with projectile radius and enemy radius
3. WHEN checking XP orb collection THEN the Game System SHALL use circle-based detection with pickup radius
4. WHEN distance between entities is less than combined radii THEN the Game System SHALL register collision
5. WHEN collision is detected THEN the Game System SHALL trigger appropriate collision response
