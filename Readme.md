README & GAME DESIGN DOCUMENT – Runner Game
Project Name
Urban Rush (placeholder title)

Engine
Unreal Engine 5.7

Author
Dan – Final Project for Unreal Course, 2026
​

1. Game Overview
Urban Rush is a short 3D runner game where the player character runs forward automatically and must avoid obstacles while collecting coins to increase their score. Colliding with people or certain obstacles reduces the score. The goal is to finish the run with the highest possible score.
​

2. Controls
Movement is based on keyboard input and is presented to the player via an in‑game UI widget.
​

A / D – Move left / right

Spacebar – Jump

S – Slide

3. Core Gameplay Mechanics
The game focuses on simple, readable mechanics suitable for a short session.
​

Automatic forward running for the main character.

Coins placed along the path that increase the score when collected and play a pickup sound.

People / obstacles that reduce the score on collision.

Repeating floor system that creates the feeling of an endless path.

On‑screen score display that updates as the player collects or loses points.

Background music that plays during gameplay.

Sound effects on coin pickup.
​

4. Technical Implementation
The project uses Blueprints and a custom Game Mode to manage game flow and scoring.
​

Custom Game Mode controls scoring, basic game rules, and user interface connection.

Player Character Blueprint handles movement (A/D), jumping, sliding, and collision with coins and obstacles.

Coin Blueprint implements collectible behavior and audio feedback.

Obstacle / Person Blueprint handles score penalty on collision.

Repeating floor setup spawns and reuses floor segments to maintain a continuous track.

UI Widget Blueprint displays the score and basic control instructions.

Audio is set up for background music and coin pickup sounds.
​
​

5. Visuals and Environment
The level uses a modular floor that repeats to create a continuous track for the runner. Basic lighting, materials, and character visuals are used to keep the path, coins, and people clearly readable during gameplay.
​

6. Modularity and Project Structure
Blueprints are separated by purpose (Characters, Environment, Pickups, UI, Game Mode) to keep logic organized and reusable. Variables and events are grouped logically to make future changes and additions easier to implement.
​

7. Audio Design
Background music plays throughout the run to support the pace of the game. Coin pickup triggers a short sound effect to give immediate feedback for successful collection.
​

