# Flight Model and Controls

## Proposed keyboard defaults
These are starting points and may change after hands-on testing.

| Input | Action |
|---|---|
| W / S | Increase / decrease throttle |
| A / D | Roll left / right |
| Up / Down | Pitch up / down |
| Q / E | Yaw left / right |
| C | Switch chase / cockpit camera |
| V | Free-look (later refinement) |
| Left mouse button | Fire primary gun |
| Right mouse button | Aim / target assistance (to be tested) |
| 1 / 2 | Select weapon slot when multiple weapons exist |

## Flight behaviour targets
- Responsive inputs without uncontrolled oscillation.
- Momentum: throttle changes should not instantly change speed.
- Roll banks the aircraft and combines with pitch to turn.
- Yaw provides directional control but does not replace banking as the primary turn method.
- Flight tuning is exposed as named parameters.
- Mouse/gamepad support can follow after keyboard handling works.

## Tuning parameters
Throttle limits and response; engine acceleration; speed-dependent control authority; pitch/roll/yaw response; angular damping; stability assistance; simplified lift/drag; optional low-speed/stall behaviour; camera lag and sensitivity.

## Implementation order
1. Stable airborne test pawn.
2. Throttle and forward acceleration.
3. Pitch, roll, and yaw independently.
4. Coordinated turns and damping.
5. Chase and cockpit cameras.
6. Camera switching and optional free-look.
7. Takeoff and landing after airborne handling is enjoyable.

## Flight test checklist
- Does throttle change speed predictably?
- Can the player hold a heading?
- Are pitch and roll consistent?
- Can the player complete a banked turn without unexpected flips?
- Is the camera readable during turns?
- Is low-speed behaviour understandable?
- Are controls comfortable and remappable?
