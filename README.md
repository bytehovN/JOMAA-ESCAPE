# JOMÂA ESCAPE

*A 2D top-down stealth and collection game inspired by the atmosphere of a Moroccan neighbourhood on Friday.*

> **Status:** In development · Playable prototype — Stage 3

## The idea behind the game

It is Friday in Morocco. The khutba is approaching, but instead of heading straight to the mosque, the main character has other plans: meeting up with their friends — the *3echran*.

The neighbourhood is familiar, the streets are full of movement, and there are people the player would rather avoid running into. The objective is simple: find your friends before time runs out, while staying out of the way of the *Shoha*.

**JOMÂA ESCAPE** is my attempt to turn a recognisable slice of everyday neighbourhood life into a playful game.

I want the game to feel lively and familiar, with a little humour and tension. The neighbourhood should feel like more than a background: it should shape how the player moves, explores, plans routes and reacts to the people around them.

This project is also a way for me to explore how a local cultural setting can inspire a game without losing its identity.

## Gameplay

Each round gives the player a limited amount of time to collect a required number of friends.

- Explore the neighbourhood using four-direction movement.
- Find and collect the *3echran* by touching them.
- Collected friends follow the player, forming a visible trail.
- Avoid the *Shoha*, who patrol, detect and pursue the player according to different behaviours.
- Collect everyone before the khutba timer reaches zero.

The player wins immediately after collecting all required friends. Getting caught or running out of time means starting again from Round 1.

### How the challenge develops

The game is designed around gradual difficulty progression:

- More friends to collect.
- Less time available.
- Additional patrol routes.
- Chasers that can investigate the player's last sensed position.

Not every round increases the difficulty. I want the progression to feel deliberate rather than simply making every round harder.

## Current build

The current playable version includes:

- Player movement and obstacle collision.
- A neighbourhood tile map with a following camera and full-map view.
- Collectible friends and follower movement.
- Named Shoha characters with different starting behaviours.
- Detection, suspicion and search mechanics.
- Patrol characters with fixed routes.
- Two chaser types introduced at different points in the progression.
- A khutba countdown, win and defeat states, and round progression.
- Settings for movement speed and the music toggle.

### Controls

| Action | Control |
|---|---|
| Move | Arrow keys or WASD |
| Toggle camera / full map | M |
| Show collision layer | C |
| Show tile grid | G |
| Show Shoha routes and home zone | P |
| Show detection zones | V |
| Show follower trail | T |
| Restart from Round 1 | R |
| Continue after a completed round | Enter |
| Skip to next round | N *(testing only)* |

The settings panel includes a movement-speed slider and a music toggle. The music option is currently a placeholder; audio has not yet been implemented.

## Project status and next steps

This repository documents an evolving project. The current playable build is a checkpoint, not the final release.

I will continue updating the project as the map, visual direction, gameplay and overall experience develop.

Feedback, ideas and constructive criticism are welcome.

---

**JOMÂA ESCAPE**  
*An ongoing personal game-development project.*
