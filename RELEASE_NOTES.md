# Breath of the Past · Beta 1.0

**Unreleased candidate · January 1, 2027**  
Proposed prerelease tag `v1.0-beta` · Target hardware Nintendo DS and DS Lite

The candidate focuses on the Great Plateau, from the opening chamber to the four trials, blessing choice and paraglider. The world beyond the Plateau is unfinished. This review contains documentation only. There is no approved playable download.

## Changes to try

- In Keh Namut, inspect the entrance recess and side walls. Jumping from the first ice pillar should no longer bypass the gate.
- In Ja Baij, look left from the moving bomb platform. The permanent wall now continues to the edge, while the intended bomb targets still break.
- Owa Daim and Keh Namut use the shared altar platform treatment and stepped collision.
- The map keeps separate zoom choices for the Plateau and world views. A compatible settings backend can preserve those choices after a clean return to the title.
- Loading at the Temple roof now makes progress in smaller reads when busy. Two fixed fourth-orb views omit hidden terrain. The field renderer also reuses prepared transforms for two stationary items.

## Test status

The normal LL450 candidate passed focused emulator tests, including the two blessing continuations through flight and recovery from a damaged newest virtual save. The complete uninterrupted campaign still needs qualification on this exact image. A short DS Lite diagnostic reached the glider award after an earlier run stalled at the rooftop prompt. The new test recorded 634 display-underflow intervals and missed the work budget on 6,740 of 8,160 updates. Stable 30 FPS and clean display output remain unverified.

Captured Memories, unlocks, replay and DLC are outside this build. Four Plateau trials are the intended scope. Distant landmarks and map coverage do not imply a complete shrine or travel network.

[Installation and saves](docs/INSTALLATION.md) · [Controls](docs/CONTROLS.md) · [Known issues](docs/KNOWN_ISSUES.md) · [Testing](docs/TEST_STATUS.md) · [Reporting](docs/REPORTING.md) · [Distribution review](docs/DISTRIBUTION_REVIEW.md)

Unofficial fan project. No affiliation with or endorsement by Nintendo is implied.
