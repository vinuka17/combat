# Game Design Document

**Working title:** Operation Iron Front  
**Genre:** Modern military vehicle combat  
**Engine:** Unreal Engine 5 (planned)  
**Initial platform:** Windows PC, local prototype  
**Status:** Pre-production; this document describes targets, not implemented features.

## Vision
Build an accessible but skill-rewarding military vehicle-combat game. The first playable slice concentrates on fighter aircraft and readable air-to-air engagements. Players should quickly understand how to fly and fight, while improving through positioning, energy management, aiming, and situational awareness.

The game may take broad inspiration from action and vehicle-combat genres, but must establish its own identity with original or properly licensed content.

## Core pillars
- Responsive aircraft handling.
- Understandable combat feedback and target awareness.
- Clear team identity and match objectives.
- A contained, optimized environment rather than an enormous empty world.
- Modular systems that can later support additional vehicle classes.

## First playable slice
- One player-controlled fictional modern fighter.
- Throttle, pitch, roll, and yaw.
- Third-person chase and first-person cockpit cameras, switchable in play.
- A compact island map with an airbase and open dogfighting space.
- A basic forward-firing weapon and simple damage model.
- One basic enemy AI aircraft prototype.
- Minimal flight/combat HUD.

This is a focused prototype, not a complete commercial game. The first milestone is a fun, repeatable flight-and-combat loop.

## Core loop
1. Enter a local test sortie or match.
2. Spawn at an airbase or in an airborne test scenario.
3. Build speed and manoeuvre to locate opposing aircraft.
4. Position for an attack while managing speed, direction, and awareness.
5. Fire and observe hit/damage feedback.
6. Complete the test objective or match, review results, and retry.

## Aircraft and flight
Use a fictionalized modern fighter. Prioritize enjoyable game handling over full real-world aerodynamic simulation. Expose tuning values for throttle response, acceleration, turn response, damping, simplified lift/drag, and control authority. Controls should be predictable and adjustable.

## Cameras
- **Chase:** third-person follow camera with useful situational visibility.
- **Cockpit:** first-person view with readable horizon and essential instruments.
- One action switches between modes.
- Free-look is a later refinement.

## Combat
Start with a straightforward forward-firing gun. Add target tracking and missiles only after aiming, target readability, and AI behaviour work. Damage and destruction should be clear without obscuring play.

## Teams and match
Plan for Blue and Red teams, with the player fighting alongside friendly AI against enemy AI. Later match systems can add team scoring, kills/deaths, respawn, timer, and victory/defeat screens. Exact score limits and duration remain tuning decisions.

## AI
Start with one enemy aircraft that can maintain flight, approach/pursue the player, turn toward a useful attack angle, and fire under simple conditions. Develop in stages: movement, target selection, pursuit, aiming, firing, evasive actions, and team coordination. AI should be fair and readable, not omniscient.

## Map
A small optimized island environment with runway, hangars, control tower, coastline/ocean, distant terrain, clear flight boundaries, and enough airspace for dogfighting. Tune dimensions during testing; avoid a huge open world in the first prototype.

## Interface
Initial HUD: speed, altitude, throttle, aircraft health, weapon state/ammunition, and a simple target cue when available. Keep the display uncluttered and readable at target resolutions.

## Future directions
Progression, unlocks, additional aircraft, ground vehicles, naval combat, combined-arms battles, and online multiplayer are future directions, not first-slice requirements.

## Success criteria
A new player can take control, understand the controls, manoeuvre without fighting the camera, engage a target, receive clear hit/damage feedback, and repeat the experience without a crash or blocking bug.
