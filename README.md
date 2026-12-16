# Connor's Game Dev Portfolio 2027

# Term 1 projects

### OOP SpaceGame

![SpaceGame2027](images/spacegmae02.png)

[Link to Source Code](https://github.com/421248-tech/Game-Dev-Portfolio/tree/main/src/SpaceGame)  

## Game Overview
Pilot a starfighter through incoming waves of asteroids and hostile ships to achieve the highest score possible. The main challenge is surviving increasingly fast and dense enemy spawns while managing ship health and ammo. Players advance by clearing score or wave thresholds and lose if their hull health reaches zero.

## How to Run
Built with Processing.
Processing version: Processing 4.3
Main sketch and project folder: `SpaceGame` / `SpaceGame.pde`
Required libraries, if any: None *(or list `Processing Sound` / `Minim` if used)*

## Controls
Mouse Move / Arrow Keys / WASD:** Steer the spaceship across the screen.
Left Click / Spacebar:** Fire primary laser weapon.
P: Pause or resume gameplay *(if implemented)*.
R: Restart the game from the Game Over screen.

## Required Foundation — 2 Points

### Three Power-Up Types
1. Health Repair — Restores +25 hull health upon pickup
2. Rapid Fire — Doubles firing rate or adds extra laser streams for 8 seconds
3. Energy sheild — Absorbs the next incoming collision without taking hull damage for 10 seconds

### Levels
Level progression is triggered every time the player reaches a score threshold

## My Chosen Additional Systems
Choose at least two: firing enemies, game over screen

## Testing
Test actions: Collided the player ship with an enemy laser, collected a Health Repair power-up, and intentionally let hull health drop to 0.
Expected result: Health decreases on hit, increases upon grabbing the power-up (capped at max health), and transitions cleanly to the Game Over screen with the updated score saved.

Actual result: Health updated accurately on collision and pickup; Game Over screen triggered at 0 HP and recorded the high score without crashing.

## Project Files and Assets
`SpaceGame.pde` — Main game loop, state management (`start`, `play`, `gameOver`), and UI rendering.
`Spaceship.pde` — Player movement, boundary checks, and health tracking.
`Laser.pde` — Projectile movement and collision detection.
`Rock.pde` / `Enemy.pde` — Obstacle and hostile ship behaviors.
`PowerUp.pde` — Collectible item spawning and buff timers.
`Star.pde` — Parallax background starfield effect.
`data/` — Custom sprites, fonts, and sound effects.

Asset credits:
Ship, asteroid, and power-up sprites created in Piskel / sourced from Kenney.nl (CC0 Public Domain).
Sound effects generated with sfxr / jsfxr.

## Known Issues
Score bugs

## Next Development Task
Smoother movement

# Term 2 Projects


## The Labyrinth MazeGame
 Its a maze game designed to lead you through 3 levels filled with snakes and health potions, once you navigate through all 3 levels, you end Up in a boss fight. Beat the boss, win the game.


<img width="1063" height="700" alt="Screenshot 2026-12-16 at 11 44 17 AM" src="https://github.com/user-attachments/assets/cb6daa64-2d46-46b8-bc66-ee01b4b81630" />

[Link to source code](https://github.com/mckay297/GameDevGroup4/tree/main/src/Labyrinthine) 
