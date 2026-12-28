# Technical Architecture

**Status:** Proposed Unreal Engine 5 architecture. Not implemented.

## Principles
- Blueprint-first, modular, and testable.
- Keep the first build local and self-contained.
- Expose tuning values instead of hard-coding flight feel.
- Separate input, aircraft movement, weapons, damage, AI, match rules, and presentation.
- Avoid premature multiplayer implementation.

## Suggested content layout
- Content/OperationIronFront/Core
- Content/OperationIronFront/Aircraft
- Content/OperationIronFront/Weapons
- Content/OperationIronFront/AI
- Content/OperationIronFront/UI
- Content/OperationIronFront/Maps
- Content/OperationIronFront/Audio
- Content/OperationIronFront/FX
- Content/OperationIronFront/Data

Exact names may change when the Unreal project is created.

## Main systems

### Aircraft pawn
**Purpose:** own aircraft physical/gameplay state.  
**Responsibilities:** consume normalized control inputs, update movement, expose speed/altitude/health, and manage aircraft tuning.  
**Inputs:** throttle, pitch, roll, yaw; optional brake/gear later.  
**Outputs:** transform, velocity, telemetry, damage/destruction events.  
**Validation:** test each axis independently and then combined manoeuvres at different speeds.

### Flight input
Maps keyboard/gamepad actions to normalized commands; applies sensitivity/inversion; handles pause and UI focus. Test mappings and ensure inputs cannot remain stuck.

### Camera manager
Owns chase/cockpit switching, smoothing, and later free-look. Test repeated switching during manoeuvres and check stability/clipping.

### Weapon component
Owns firing cadence, cooldown, ammunition if applicable, projectile/trace creation, and hit events. Test cadence, range, collision, and firing during turns.

### Damage component/interface
Standardizes health, damage application, destruction state, and events for aircraft and future vehicles. Test repeated hits, zero-health transition, duplicate destruction prevention, and friendly-fire rules.

### AI controller
Selects a target, steers toward a desired heading/position, manages distance, decides when to fire, and recovers from invalid states. Test target acquisition, pursuit, firing, and target loss.

### Team and match manager
Manages team identity, spawn assignment, scoring, timer, respawn, and match completion. Validate team filtering and match-end conditions.

### HUD
Displays telemetry, health, weapon state, target cues, and match state. Prefer stable data interfaces over reaching into unrelated Blueprint internals.

## Data and interfaces
Use data assets or structured configuration for aircraft tuning and weapon parameters. Define common damageable and targetable interfaces. Keep UI dependent on a stable telemetry/state interface.

## Future networking
Do not add replication to the first local prototype without a concrete requirement. Later research should cover authoritative match state, replicated vehicle state, prediction/smoothing, weapon validation, team ownership, and bandwidth.

## Performance
Start with one player aircraft and few AI actors. Use simple collision, LODs, restrained effects, and sensible draw distances. Profile on the actual target PC; do not promise a frame rate before hardware is confirmed.

## Test strategy
Create repeatable scenarios for acceleration, level flight, turns, camera switching, weapon cadence, hit registration, destruction, AI pursuit, and scoring. Test editor and packaged builds when available.
