# First 30 Days: Preparation and Prototype Plan

The schedule is conditional on access to the target development PC. Until then, focus on documentation, environment checks, and decisions.

## Week 1 — Confirm the environment
- Confirm target PC CPU, GPU, RAM, storage, OS, and free disk space.
- Select an Unreal Engine 5 version based on hardware and compatibility.
- Install only after checking requirements and disk space.
- Create the Unreal project and source-control ignore rules when ready.
- Verify Git workflow with a small test change.

**Exit:** confirmed hardware/engine choice and clean project setup.

## Week 2 — Aircraft blockout and input
- Create a placeholder aircraft pawn.
- Implement throttle and forward movement.
- Add pitch, roll, and yaw independently.
- Create a repeatable flight test map.
- Record tuning values and problems.

**Exit:** stable controllable airborne placeholder.

## Week 3 — Camera and flight tuning
- Add third-person chase camera.
- Add first-person cockpit placeholder camera.
- Add camera switching.
- Tune banking, turn response, damping, and camera lag.
- Test control remapping feasibility.

**Exit:** player can fly and switch cameras without losing control.

## Week 4 — First combat experiment
- Add a simple forward gun prototype.
- Add hit detection and a basic health component/interface.
- Add hit feedback and one destruction event.
- Prototype enemy aircraft movement/approach.
- Record test notes and prioritize iteration.

**Exit:** repeatable local flight-and-fire experiment with limitations documented.

## End-of-month review
Record what works, what feels wrong, performance observations, blockers, and the next three tasks. Do not move to team-match features until flight and basic combat are stable.
