# Playtest downloads

| Minecraft | GitHub pre-release | Editions | Validation |
| --- | --- | --- | --- |
| 26.1.2 | [playtest-26.1.2-upstream-refresh](https://github.com/rot-tools/Rot-Client/releases/tag/playtest-26.1.2-upstream-refresh) | Lite and first Plus candidate | Automated build and edition checks passed; Minecraft gameplay test pending. |
| 26.2 | [playtest](https://github.com/rot-tools/Rot-Client/releases/tag/playtest) | Lite and Plus | Automated build and edition checks passed; current edition split needs separate gameplay testing. |
| 26.3 | [playtest-26.3-upstream-refresh](https://github.com/rot-tools/Rot-Client/releases/tag/playtest-26.3-upstream-refresh) | Lite and Plus | Automated checks passed; owner confirmed the reported 26.3 UI fixes in Minecraft. Wider gameplay testing remains open. |

Each release includes playable JARs and `SHA256SUMS.txt`. Download **one edition for your exact Minecraft version**, verify its checksum, and enable only that edition in Prism. The rolling 26.2 `playtest` assets are replaced after green pushes to `development`; the version-specific releases have their own tags.

Please test startup, dashboard, old-profile migration, HUD controls, reconnect, restart, and any feature you use. Compare Plus-only controls with Lite's catalog. A green build is packaging evidence, not proof that all gameplay works or that Lite is ready for public Modrinth or CurseForge publication. Report findings in [Discussions](https://github.com/rot-tools/Rot-Client/discussions).

## Mining and Pet HUD candidate (2026-10-01)

Pet/commission parsing, SkyMall and HOTM hints, public Dwarven waypoints, and the optional Hypixel Mod API callback adapter were repaired across all three versions. Plus also has a manual Puzzler target and estimated Pickobulus footprint. Both editions have a movable Pickobulus timer with ready alert settings. Tests: 26.2/26.3 each 2,429 shared + 208 Plus; 26.1.2 2,430 shared + 208 Plus, all passing.

These additions need controlled Minecraft testing. Pet XP requires an observed server progress row. Pickobulus geometry, cooldown modifiers, and complete gemstone/non-target area accounting are not verified; preview counts never credit the session ledger. The waypoint list contains 22 verified public anchors and is not complete coverage of every modern sub-area.

See [implementation and test checklist](https://github.com/rot-tools/Rot-Client/blob/development/docs/MINING_HUD_FIXES.md).

## Upstream compatibility candidate (2026-10-08)

All three targets have Lite and Plus candidates: 2.0.2 on 26.2/26.3 and 2.1.1 on 26.1.2. Current source/release/license comparisons for ten requested mods are pinned. Terminal state/click queues, Slayer spawn/dagger handling, Pet/commission observations and API retry behavior were repaired. New gameplay validation remains pending; existing canonical mining quantities are unchanged. See [scope, provenance and remaining work](https://github.com/rot-tools/Rot-Client/blob/development/docs/UPSTREAM_REFRESH_2026-10-08.md).
