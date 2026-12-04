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

The current playable version is **Milestone 5B — Stage 3**.

It includes:

- Player movement and obstacle collision.
- A neighbourhood tile map with a following camera and full-map view.
- Collectible friends and follower movement.
- Named Shoha characters with different starting behaviours.
- Detection, suspicion and search mechanics.
- Patrol characters with fixed routes.
- Two chaser types introduced at different points in the progression.
- A khutba countdown, win and defeat states, and round progression.
- Settings for movement speed and the music toggle.

**The Stage 3 build has been tested by me in the browser.** It is a working prototype, not the finished game.

Some parts of the final vision are still being developed, especially the definitive neighbourhood artwork, visual polish, audio and further gameplay refinement. The current prototype should not be mistaken for the final presentation of the game.

## My vision for the final version

I intend to continue developing JOMÂA ESCAPE beyond this prototype.

My goal is to build a more complete and visually cohesive game, with:

- A detailed HD pixel-art neighbourhood inspired by Moroccan urban environments.
- A definitive map that preserves the layout and identity of the neighbourhood.
- More polished character designs, animations and visual feedback.
- Sound effects and a soundtrack that responds to the game's progression.
- More refined patrol and chaser behaviour.
- Better balancing and playtesting across the rounds.
- A more complete and intuitive user experience.

I want the final result to feel like a small, recognisable world that the player can learn and navigate, rather than just a collection of mechanics.

## Development approach

I am building this project incrementally.

Instead of trying to create the entire game at once, I divided the work into milestones. Each milestone introduces a set of features, which I review and test before moving forward.

I use AI tools as part of the development process, but the project is guided by my own decisions.

My role includes:

- Defining the concept and the intended player experience.
- Writing and refining gameplay rules.
- Making design decisions about characters, movement, detection and progression.
- Directing AI-assisted implementation through specifications and iterative prompts.
- Reviewing the generated work, identifying problems and requesting corrections.
- Testing the playable builds myself and deciding whether the results match the intended behaviour.

For me, using AI is not simply about asking it to generate a game. It is about learning how to communicate a clear idea, break it into manageable problems, evaluate the output and keep control of the direction of the project.

## Technology

- **HTML5**
- **CSS**
- **JavaScript**
- **HTML Canvas**
- **AI-assisted development**

The current prototype is a standalone HTML file and does not require a build system or external libraries.

## Running the prototype

1. Download or clone this repository.
2. Open `index_milestone5B_stage3.html` in a modern web browser.
3. Start playing.

No installation is required for the current prototype.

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