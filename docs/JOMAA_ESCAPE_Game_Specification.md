# JOMÂA ESCAPE

## Game Design & Gameplay Specification

**Version 1.0 --- Gameplay Frozen**

This document is the reference specification for the first playable
version of JOMÂA ESCAPE. Treat confirmed gameplay rules as fixed. Do not
silently change them; ask the user before changing any of them.

------------------------------------------------------------------------

## 1. Game concept

**Title:** JOMÂA ESCAPE

**Premise:** It is Friday in Morocco. The main character is supposed to
go to the mosque for Jomâa prayer and hear the khutba, but instead meets
friends (the "3echran"). The player must collect the required friends
before the khutba timer expires while avoiding "Shoha" members.

Shoha include: - The father - The f9eeh d jama3 - Mool el hanoot - The
grandfather - Other Shoha characters

Ordinary pedestrians are harmless and do not affect gameplay.

## 2. Core round loop

1.  A round starts and its khutba countdown begins.
2.  The player explores the neighbourhood and collects the required
    number of 3echran.
3.  A friend is collected by touching them.
4.  The player wins immediately when all required 3echran have been
    collected. The player does **not** need to reach a meeting point.
5.  The player loses if caught by a Shoha member or if the timer expires
    before all required friends are collected.
6.  Defeat returns the game to Round 1 and resets all gameplay progress
    and initial conditions.
7.  Only the player's settings persist after defeat: movement-speed
    setting and music on/off.

Each round must reinitialize NPCs, NPC timers, friend positions, the
khutba timer, and other round-specific state.

## 3. Player

-   2D top-down pixel-art presentation.
-   Four-direction movement: up, down, left, right.
-   No jumping.
-   The player cannot leave the map or pass through solid obstacles.
-   Movement speed has a default value and can be changed at any time in
    Settings.
-   Changing the player speed scales **all moving entities** by the same
    multiplier, preserving their relative speed ratios. For example, a
    shopkeeper who is 1.3× the player's speed remains 1.3× the player's
    speed.
-   Followers move at the player's speed.
-   If diagonal movement is implemented, normalize it so diagonal
    movement is not faster than horizontal or vertical movement.

## 4. Friends (3echran)

-   Spawn at random valid walkable positions at the start of each round.
-   Do not spawn inside the mosque.
-   Distribute spawn positions across the map rather than clustering
    them together.
-   A friend may spawn inside a moving Shoha member's detection area.
-   When the player touches a friend:
    -   The friend is collected.
    -   The collected counter updates.
    -   A reward sound plays.
    -   The friend follows the player.
-   Followers form a visible trail behind the player using movement
    history or waypoints. They must not stack directly on top of the
    player.
-   Followers cannot be caught separately by Shoha.

## 5. Shoha characters and starting behaviour

### F9eeh

-   Starts at the mosque.
-   Remains there.
-   Does not patrol the neighbourhood.

### Father

-   Starts at the player's home.
-   Leaves 15 seconds after the round begins.
-   Travels from home toward the mosque.
-   Once he reaches the mosque, he is marked as inside, stops moving,
    and no longer searches the neighbourhood.
-   Moves at the player's speed.

### Mool el hanoot

-   Starts at his shop.
-   Begins moving toward the mosque at the start of the round.
-   Moves faster than the player.

### Grandfather

-   Starts 35% along the route from the player's home to the mosque.
-   Begins moving toward the mosque at the start of the round.
-   Moves slower than the player.

### Other Shoha

-   Patrol randomized routes.
-   Have varying movement speeds.
-   Respect map obstacles and boundaries.
-   Can change direction when encountering obstacles.
-   When they arrive at the mosque, they are marked as inside and stop
    moving; they no longer patrol or search the neighbourhood.

## 6. Detection system --- confirmed hybrid model

Each Shoha character has an independent detection state and independent
timers.

### Stage A: proximity suspicion

-   Entering a Shoha member's proximity radius starts suspicion.
-   If the player leaves the proximity radius before more than 2 seconds
    have elapsed, suspicion disappears.
-   If the player remains inside the proximity radius for more than 2
    seconds, the Shoha turns toward the player and begins searching with
    vision.
-   Proximity alone does not immediately cause defeat.

### Stage B: directional vision

-   Vision is a directional cone in front of the Shoha.
-   The cone has a technical distance and angle to be chosen during
    implementation and testing.
-   If the player enters the vision cone, the vision timer begins.
-   If the player escapes the vision cone before more than 3 seconds
    have elapsed, suspicion disappears.
-   If the player remains inside the vision cone for more than 3
    seconds, the player is caught and the round ends in defeat.
-   Solid walls and obstacles completely block vision.

### Detection feedback

-   The game should build a stressful atmosphere when the player is near
    Shoha.
-   Provide visual and/or audio feedback when suspicion begins.
-   Make feedback more urgent when the player is seen.

### Implementation details still open

The exact proximity radius, vision distance, cone angle, and how long a
Shoha remains in search mode after turning are technical values to
determine through testing. Choose sensible initial defaults and make
them easy to tune. Do not change the confirmed 2-second proximity and
3-second vision rules.

If a Shoha loses sight of the player, use a sensible, testable
search/patrol behaviour. Do not invent a new gameplay penalty.

## 7. Map, collision, and camera

-   The map is based on the user's real neighbourhood.
-   The user will provide a satellite view and a geometric map
    reference.
-   The satellite image is a reference, not necessarily the final game
    background.
-   Build two separate conceptual layers:
    1.  **Visual layer:** buildings, roads, houses, mosque, shops, and
        decorative objects.
    2.  **Walkability/collision layer:** walkable surfaces, solid
        obstacles, and map boundaries.
-   The player and NPCs must respect the collision layer.
-   Two camera modes:
    -   **Player view:** camera follows or centres on the player.
    -   **Full-map view:** shows the whole map.
-   A button toggles between these camera modes.
-   Full-map view displays the player, friends, and Shoha positions in
    real time.

Map geometry, walkable areas, obstacle placement, tile size, and spawn
locations will be finalized after the user supplies map references.

## 8. Difficulty progression

Difficulty is controlled by three factors: 1. Required number of
3echran. 2. Khutba timer duration. 3. Number or frequency of Shoha.

**Important progression rule:** At most one difficulty factor may
increase in a single round. Never increase multiple factors in the same
round.

The displayed difficulty level increases only when one of those factors
increases.

Exact values and the progression schedule are still to be configured.
Keep them in one easy-to-edit configuration area.

### Music tempo progression

-   Music playback tempo increases by 0.2× after every three accumulated
    difficulty-level increases.
-   Examples:
    -   0 increases: 1.0× tempo
    -   3 increases: 1.2× tempo
    -   6 increases: 1.4× tempo
    -   9 increases: 1.6× tempo
-   This changes playback tempo, not volume.

## 9. User interface

The game interface should include: - Round number. - Difficulty level. -
Required/collected 3echran counter. - Khutba countdown. - Settings
button. - Rules button. - Camera/full-map toggle.

### Settings

-   Music on/off.
-   Player movement speed.
-   Settings persist after defeat and restart.

### Rules screen

Explain: - The objective. - How to collect friends. - The khutba
countdown. - How Shoha detection works. - Victory and defeat conditions.

## 10. Audio and feedback

-   Play a reward sound when a friend is collected.
-   Provide a tense atmosphere near Shoha.
-   Use stronger, more urgent feedback when a Shoha has detected the
    player.
-   Music can be switched on or off in Settings.
-   Music tempo follows the difficulty progression described above.
-   Use temporary or placeholder audio during the functional prototype.
    Do not spend credits creating polished audio before the gameplay
    works.

## 11. Technical direction

Recommended first implementation: - Browser-based 2D game. - HTML, CSS,
and JavaScript. - Canvas for rendering. - Phaser may be considered if it
clearly reduces complexity, but do not add a framework without
explaining why it is useful.

No backend, user accounts, multiplayer, or database are needed for the
initial prototype.

Suggested code responsibilities/modules: - Game - Player - Map - NPC -
Shoha - Friend - Follower - RoundManager - DifficultyManager -
AudioManager - UI

The architecture may be adjusted if a simpler structure is more suitable
for the first prototype. Avoid overengineering.

## 12. Suggested development order

Build and test the mechanics before pixel-art polish.

1.  Create the minimal project and make it run in a browser.
2.  Implement the map, boundaries, walkable areas, and collision.
3.  Implement player movement.
4.  Implement player-follow camera and full-map camera toggle.
5.  Implement NPC movement and routes.
6.  Implement proximity and vision detection, including wall blocking.
7.  Implement friend spawning and collection.
8.  Implement follower trails using movement history or waypoints.
9.  Implement the khutba timer.
10. Implement victory, defeat, and complete round reset.
11. Implement difficulty progression with the one-factor-per-round rule.
12. Implement persistent settings and audio tempo.
13. Replace placeholders with pixel-art visuals and polish the UI/audio.

Work in small milestones. At the end of each milestone, provide exact
test instructions and wait for the user's result before proceeding.

## 13. MVP acceptance criteria

The first playable prototype is successful when: - It runs in a
browser. - The player can move in four directions. - The player cannot
pass through obstacles or leave the map. - Both camera modes work. -
Shoha follow their intended initial routes and respect obstacles. -
Proximity suspicion and directional vision work as specified. - Walls
block vision. - Friends spawn in valid locations and can be collected. -
Collected friends follow in a visible trail. - The timer works. -
Victory occurs immediately after collecting all required friends. -
Defeat occurs if the player is caught or time expires first. - Defeat
resets gameplay to Round 1. - Speed and music settings persist after
defeat. - Difficulty increases at most one factor per round. - Music
tempo increases by 0.2× per three accumulated difficulty increases.

## 14. Open technical values and decisions

The following are not yet fixed and should be selected as initial
tunable values, then tested: - Player default speed. - Relative speed
multipliers for each moving Shoha. - Proximity radius. - Vision distance
and cone angle. - Search duration and patrol-resumption behaviour. -
Timer duration per round. - Required friends per round. - Shoha
count/frequency per round. - Patrol routes and spawn positions. - Map
tile size and resolution. - UI layout and sound assets. - Exact
difficulty progression schedule.

Do not treat these open technical values as permission to change the
confirmed rules. Explain proposed defaults before implementation when
the choice materially affects gameplay.

------------------------------------------------------------------------

## 15. Collaboration rules for the assistant

-   Treat this document as the source of truth for confirmed gameplay.
-   Ask before changing any confirmed rule.
-   Explain technical concepts in beginner-friendly language.
-   Keep work incremental and token-efficient.
-   Prefer the smallest useful implementation over a large, complicated
    one.
-   Do not generate polished art or use Higgsfield/MCP unless the user
    explicitly authorizes it.
-   Do not assume access to the user's local computer or files. The user
    is using Claude on the web.
-   Give clear instructions for saving, running, and testing every
    deliverable.
