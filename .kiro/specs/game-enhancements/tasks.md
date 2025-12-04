# Implementation Plan

- [x] 1. Implement score persistence system





  - Add localStorage integration for high score tracking
  - Create functions: `saveHighScore()`, `loadHighScore()`, `checkAndUpdateHighScore()`
  - Initialize high score on game load
  - Update high score on game over
  - Display high score on start screen and during gameplay
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

- [ ]* 1.1 Write property test for high score persistence
  - **Property 1: High score persistence**
  - **Validates: Requirements 1.1, 1.3**

- [ ]* 1.2 Write property test for high score initialization
  - **Property 2: High score initialization**
  - **Validates: Requirements 1.4**

- [ ]* 1.3 Write property test for high score retrieval
  - **Property 3: High score retrieval**
  - **Validates: Requirements 1.2**

- [ ]* 1.4 Write unit tests for storage functions
  - Test saveHighScore writes to localStorage
  - Test loadHighScore returns 0 when empty
  - Test loadHighScore returns stored value
  - _Requirements: 1.1, 1.2, 1.4_


- [x] 2. Implement particle system foundation




  - Create particle array and base particle structure
  - Implement `updateParticles()` function for lifecycle management
  - Implement `drawParticles()` function with opacity-based rendering
  - Add particle cleanup logic (expired particles, off-screen particles)
  - Integrate particle update and draw into main game loop
  - _Requirements: 2.1, 2.2, 2.3, 2.4, 3.3, 4.3, 5.5_

- [ ]* 2.1 Write property test for particle opacity decay
  - **Property 7: Particle opacity decay**
  - **Validates: Requirements 2.2, 2.4, 3.4, 4.4**

- [ ]* 2.2 Write property test for particle cleanup
  - **Property 8: Particle cleanup**
  - **Validates: Requirements 2.3, 3.3, 4.3**

- [x] 3. Implement trail particle effects





  - Create `spawnTrailParticle(x, y)` function
  - Add trail spawning logic in player update (spawn when moving)
  - Configure trail particle properties (size, color, lifetime, opacity)
  - Ensure trail particles remain stationary after spawn
  - _Requirements: 2.1, 2.5_

- [ ]* 3.1 Write property test for trail spawning during movement
  - **Property 5: Trail spawning during movement**
  - **Validates: Requirements 2.1**

- [ ]* 3.2 Write property test for trail particle stationarity
  - **Property 6: Trail particle stationarity**
  - **Validates: Requirements 2.5**

- [x] 4. Implement explosion particle effects





  - Create `spawnExplosion(x, y)` function
  - Add explosion spawning on player-enemy collision
  - Generate 8-12 particles with radial outward velocities
  - Configure explosion particle properties (size, colors, lifetime)
  - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ]* 4.1 Write property test for explosion spawning on collision
  - **Property 10: Explosion spawning on collision**
  - **Validates: Requirements 3.1**

- [ ]* 4.2 Write property test for explosion particle radiation
  - **Property 11: Explosion particle radiation**
  - **Validates: Requirements 3.2**

- [x] 5. Implement sparkle particle effects





  - Create `spawnSparkles(x, y)` function
  - Add sparkle spawning on power-up collection
  - Generate 6-10 particles with varied trajectories
  - Configure sparkle particle properties (size, color, rotation, lifetime)
  - Add rotation animation to sparkle particles
  - _Requirements: 4.1, 4.2, 4.3, 4.4_

- [ ]* 5.1 Write property test for sparkle spawning on pickup
  - **Property 12: Sparkle spawning on pickup**
  - **Validates: Requirements 4.1**

- [ ]* 5.2 Write property test for sparkle trajectory variation
  - **Property 13: Sparkle trajectory variation**
  - **Validates: Requirements 4.2**

- [x] 6. Implement confetti particle effects





  - Create `spawnConfetti()` function
  - Add confetti trigger when current score exceeds high score
  - Generate 30-50 particles distributed across screen width
  - Configure confetti properties (random colors, sizes, rotation)
  - Implement gravity simulation for confetti (increasing y-velocity)
  - Add spatial cleanup for particles below screen
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

- [ ]* 6.1 Write property test for confetti spawning on high score
  - **Property 14: Confetti spawning on high score**
  - **Validates: Requirements 5.1**

- [ ]* 6.2 Write property test for confetti distribution
  - **Property 15: Confetti distribution**
  - **Validates: Requirements 5.2**

- [ ]* 6.3 Write property test for confetti property variation
  - **Property 16: Confetti property variation**
  - **Validates: Requirements 5.3**

- [ ]* 6.4 Write property test for confetti gravity simulation
  - **Property 17: Confetti gravity simulation**
  - **Validates: Requirements 5.4**

- [ ]* 6.5 Write property test for spatial particle cleanup
  - **Property 9: Spatial particle cleanup**
  - **Validates: Requirements 5.5**


- [x] 7. Refine player movement physics




  - Add acceleration, maxSpeed, and friction properties to player object
  - Modify `updatePlayer()` to use gradual acceleration instead of direct speed application
  - Implement velocity clamping to maxSpeed
  - Adjust friction value for smoother deceleration
  - Reduce maxSpeed to improve control (from 2.8 to ~2.0)
  - Test movement feel with power-up collection scenarios
  - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [ ]* 7.1 Write property test for gradual acceleration
  - **Property 18: Gradual acceleration**
  - **Validates: Requirements 6.1, 6.4**

- [ ]* 7.2 Write property test for velocity deceleration
  - **Property 19: Velocity deceleration**
  - **Validates: Requirements 6.2**

- [ ]* 7.3 Write property test for velocity capping
  - **Property 20: Velocity capping**
  - **Validates: Requirements 6.3**

- [ ]* 7.4 Write unit tests for movement physics
  - Test velocity clamping at maxSpeed
  - Test acceleration bounds
  - Test friction reduces velocity
  - _Requirements: 6.1, 6.2, 6.3_

- [x] 8. Polish and integrate all features





  - Verify rendering order (trails behind player, explosions/sparkles/confetti on top)
  - Test all particle effects trigger correctly during gameplay
  - Verify high score display on start screen and during gameplay
  - Ensure confetti triggers only once per high score achievement
  - Test performance with maximum particle count (500 particles)
  - Add error handling for localStorage unavailability
  - _Requirements: All_

- [ ] 9. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.
