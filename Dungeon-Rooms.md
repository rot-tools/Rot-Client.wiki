# Modern dungeon rooms and secrets (26.3)

2.0.8 adapts Noamm's pinned 140-room data and matching core hash, full-shape
rotations, typed secret pickups/bat deaths, server room action-bar totals and
Three Weirdos' rotated NPC chest offset. All implementation/data stay in Plus.
Party-wide sidebar changes and entity disappearance are no longer used as
local room/secret credit. Prior shared dashboard/mining and F7 fixes remain.

2,519 shared + 301 Plus tests, Java25 build and both JAR verifiers pass.
Minecraft gameplay remains pending; this is not complete upstream parity.
See the [source pins, detailed API audit and runtime checklist](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/DUNGEON_ROOMS_2026-10-12.md).

Common room logic applies across Entrance/F1-F7/M1-M7, but boss/device guards
and floor-specific layouts require separate tests. Teammates' server room
counts do not identify each secret's finder. Rot has no new party websocket.
Devonian's per-player secret reporting uses cooperating clients, not inference
from the global sidebar. Remote/unseen secret actions cannot be invented.

Remaining implementation: Party Finder's outdated SkyCrypt route/schema and
stats provider; exact normal/master PBs and units; TP Maze packet links;
Simon input/playback transitions; current conditional F7/M7 timing; room
rendering and score projection comparisons. Two-player/all-floor gameplay and
the public Lite release audit remain open. [[Playtest]] holds the current JARs.