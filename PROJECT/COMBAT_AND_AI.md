# Combat and AI Design

## First weapon
Start with a forward-firing gun. The first implementation needs fire input, cooldown/fire rate, projectile or trace, hit detection, damage event, and visible hit feedback. Choose projectile versus line trace after testing feel, range, and performance.

## Damage
A shared damage interface/component should support current/max health, damage source and amount, hit feedback, a destruction event fired once, team/friendly-fire policy, and later extension to subsystem damage. A single health value is enough for the first slice.

## Targeting
Begin with a simple forward cone or distance check. Do not show a guaranteed lock unless a lock system exists. Missile lock-on is a later feature requiring clear acquisition, loss, and launch feedback.

## AI development stages
1. Movement: maintain flight and avoid instability.
2. Target selection: find a valid opposing aircraft.
3. Pursuit: steer toward a useful intercept direction.
4. Attack: fire within basic range/angle conditions.
5. Defence: add simple evasive manoeuvres.
6. Team behaviour: coordinate targets and avoid friendly fire where practical.

## Fairness
AI should obey the same broad movement/combat constraints as the player. Avoid impossible turns, omniscient awareness, or invalid firing. Add development debug views for target direction, desired heading, attack range, and decision state.

## Later team battle
Blue/Red identity, friendly/enemy filtering, kill/score events, safe respawns, match timer, configurable score limit, and win/lose/restart flow.

## Test cases
Misses, hits, repeated hits, destruction, friendly fire, target loss, out-of-range behaviour, firing cooldown, and simultaneous kill events.
