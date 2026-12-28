# Operation Iron Front

An original modern military vehicle-combat game, beginning with fighter aircraft combat and designed to expand into combined arms.

**Status:** Pre-production. This repository currently contains planning and design documentation; no Unreal project or gameplay systems are implemented yet.

## First playable target
A local Windows prototype in Unreal Engine 5 with one controllable modern fighter, responsive flight controls, third-person chase and first-person cockpit cameras, a compact island air-combat map, a basic weapon/damage loop, and an initial enemy AI aircraft.

## Design pillars
- Flight first: make aircraft handling responsive and enjoyable before adding complexity.
- Readable combat: communicate threats, targets, weapon state, hits, damage, and match outcomes.
- Expandable foundation: leave room for helicopters, ground vehicles, naval vessels, and larger battles.
- Original identity: use broad genre inspiration only; use original or properly licensed content.
- Practical scope: Blueprint-first, performance-conscious, and free assets unless paid spending is explicitly approved.

## Initial scope
1. One player fighter aircraft.
2. Throttle, pitch, roll, and yaw.
3. Chase and cockpit cameras with switching.
4. Compact island airbase and dogfighting space.
5. Basic gun/projectile firing, damage, and destruction feedback.
6. Initial enemy AI aircraft.
7. Later: Blue/Red teams, scoring, respawn, timer, and match results.

Online multiplayer is not required for the first playable build.

## Documentation
- [Game design](PROJECT/GAME_DESIGN.md)
- [Technical architecture](TECHNICAL/ARCHITECTURE.md)
- [Flight and controls](PROJECT/FLIGHT_AND_CONTROLS.md)
- [Combat and AI](PROJECT/COMBAT_AND_AI.md)
- [Visual direction](DESIGN/VISUAL_DIRECTION.md)
- [Six-month roadmap](ROADMAP/ROADMAP.md)
- [First 30 days](ROADMAP/FIRST_30_DAYS.md)
- [Backlog](TASKS/BACKLOG.md)
- [Asset requirements](ASSETS/ASSET_REQUIREMENTS.md)
- [Project foundation decision](DECISIONS/0001-project-foundation.md)
- [Agent instructions](AGENTS.md)

## Rules
- Do not describe planned systems as implemented.
- No paid assets, subscriptions, APIs, or services without the Game Director's explicit approval.
- No paid OpenAI API calls.
- Confirm target hardware and Unreal version before starting Unreal implementation.
- Record each external asset's source and license before adoption.

The Game Director has final approval over scope, design, spending, and major technical decisions.
