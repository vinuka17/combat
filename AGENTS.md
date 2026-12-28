# Agent and Contributor Instructions

## Project identity
Operation Iron Front is an original modern military vehicle-combat game. Initial development focuses on fighter aircraft. Longer-term possibilities include attack aircraft, helicopters, tanks, armored vehicles, naval vessels, larger battlefields, and team multiplayer.

## Current phase: pre-production
This repository currently contains planning documentation. Do not claim an Unreal project, playable build, assets, screenshots, or gameplay systems exist unless they have actually been produced and verified.

## Constraints
- Unreal Engine 5 is the intended engine; Blueprint-first, C++ only where it clearly helps.
- First playable target is a local Windows game, not a browser game.
- Online multiplayer is not required for the first playable build.
- No paid assets, subscriptions, APIs, services, or purchases without explicit approval from the Game Director.
- No paid OpenAI API calls.
- Use original content or assets with clear compatible licenses. Do not copy protected game assets, maps, branding, UI, or audio.
- Do not assume the exact Unreal version or target hardware until confirmed.
- Keep scope small and testable.

## Working method
1. Read relevant project and technical documents before proposing changes.
2. Separate confirmed decisions from assumptions and proposals.
3. Prefer small milestones with explicit validation.
4. Document responsibilities, dependencies, inputs/outputs, failure cases, and tests.
5. Keep README, design, architecture, roadmap, and backlog consistent.
6. For each external asset, record source URL, creator, license, commercial-use terms, compatibility, and file size when known.
7. Never describe planned work as completed.
8. Avoid committing Unreal build output, caches, Saved, Intermediate, or DerivedDataCache unless explicitly required.

## Approval required
Ask before changing the core direction, introducing online services, committing to paid tooling/assets, significantly expanding first-playable scope, or replacing an established decision.

## Session report
After substantial work, report files changed, branch and commit, decisions/assumptions, validation performed, blockers, and next steps.
