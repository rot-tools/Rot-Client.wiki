# Bounded dungeon scans and solver observation

Current Plus checkpoint: **2.0.9+mc26.3**. Simon uses ordered server flashes
and powered-button acknowledgments; TP Maze uses verified rotated frames and
server teleport/yaw evidence. Source revisions and notices for NoammAddons
(CC0) and Odin (BSD-3-Clause) are retained.

World scans run in bounded slices. Diorite and door rendering reuse cached
positions; map terrain is decoded only when its content/identity/floor changes,
while players remain live. True chunk state keeps the glass display out of
room hashes. New dungeon code is absent from Lite.

Java25 build, **2,520 shared +345 Plus tests** and both JAR boundary checks
pass. [PR #77](https://github.com/rot-tools/Rot-Client/pull/77) is merged at
`7bcad27`; PR and post-merge GitHub builds pass.

**Ready for Runtime Test**, not runtime Complete. Actual FPS measurements,
all Simon rounds, maze rotations/ability rejection, door/pillar cache updates,
and all-floor/two-player gameplay remain pending. Party Finder's stats
backend/schema and conditional boss timings remain open.

The [complete checkpoint and playtest list](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/DUNGEON_SCANS_2026-10-12.md)
documents operation limits and practical limitations. See [[Playtest]] for
the matching download and [[Which JAR]] for edition boundaries.
