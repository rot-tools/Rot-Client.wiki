# Playtest downloads

| Minecraft | GitHub pre-release | Editions | Validation |
| --- | --- | --- | --- |
| 26.1.2 | [playtest-26.1.2-upstream-refresh](https://github.com/rot-tools/Rot-Client/releases/tag/playtest-26.1.2-upstream-refresh) | Lite and first Plus candidate | Automated build and edition checks passed; Minecraft gameplay test pending. |
| 26.2 | [playtest](https://github.com/rot-tools/Rot-Client/releases/tag/playtest) | Lite and Plus | Automated build and edition checks passed; current edition split needs separate gameplay testing. |
| 26.3 | [playtest-26.3-autism-movement](https://github.com/rot-tools/Rot-Client/releases/tag/playtest-26.3-autism-movement) | Lite and Plus | 2.0.12 adds AirJump modes and optional AutoTool inventory/delay controls. 2,536 shared +394 Plus tests and both verifiers pass. Nine adapted surfaces; gameplay/FPS and remaining migration work pending. See [[AUTISM Utilities]]. |

Future maintenance targets 26.3 only, for both editions. Older-version artifacts
are retained and are not rebuilt or reinstalled by this follow-up.

Each release includes playable JARs and `SHA256SUMS.txt`. Download **one edition for your exact Minecraft version**, verify its checksum, and enable only that edition in Prism. The rolling 26.2 `playtest` assets are replaced after green pushes to `development`; the version-specific releases have their own tags.

Please test startup, dashboard, old-profile migration, HUD controls, reconnect, restart, and any feature you use. Compare Plus-only controls with Lite's catalog. A green build is packaging evidence, not proof that all gameplay works or that Lite is ready for public Modrinth or CurseForge publication. Report findings in [Discussions](https://github.com/rot-tools/Rot-Client/discussions).

## Mining and Pet HUD candidate (2026-10-01)

Pet/commission parsing, SkyMall and HOTM hints, public Dwarven waypoints, and the optional Hypixel Mod API callback adapter were repaired across all three versions. Plus also has a manual Puzzler target and estimated Pickobulus footprint. Both editions have a movable Pickobulus timer with ready alert settings. Tests: 26.2/26.3 each 2,429 shared + 208 Plus; 26.1.2 2,430 shared + 208 Plus, all passing.

These additions need controlled Minecraft testing. Pet XP requires an observed server progress row. Pickobulus geometry, cooldown modifiers, and complete gemstone/non-target area accounting are not verified; preview counts never credit the session ledger. The waypoint list contains 22 verified public anchors and is not complete coverage of every modern sub-area.

See [implementation and test checklist](https://github.com/rot-tools/Rot-Client/blob/development/docs/MINING_HUD_FIXES.md).

## 26.3 mining observation repairs (2026-10-08)

The 2.0.4 candidate repairs cached Pickobulus countdowns and scoped ability
lore, Sky Mall current-effect observations/expiry and HOTM hint-only mode.
Plus Puzzler validates the ten-arrow challenge and its floor marker; estimated
Pickobulus previews invalidate stale tool/location/tracker contexts and apply
bounded scans. No preview counts credit canonical mining quantities.
Controlled Minecraft validation and exact server-geometry evidence remain
open. See the [implementation and manual checklist](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/MINING_STATE_FIXES_2026-10-08.md).

Java 25 build, 2,508 shared + 251 Plus tests, both JAR verifiers and diff checks
pass; no test failures, errors or skips. Automated checks do not establish
runtime correctness or a public Lite release approval.

## Preceding 26.3 follow-up (2026-10-08)

The 2.0.3 candidate adds per-menu Rubix goals, server-state guarded terminal
acknowledgements, Pets-menu authority across pages/searches, a bounded local
cocoon/restart ownership chain and optional public commission destinations.
Existing mining quantities remain authoritative. New runtime tests and wider
upstream modules remain open. See the [follow-up and manual checklist](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/UPSTREAM_FOLLOWUP_2026-10-08.md).

## Upstream compatibility candidate (2026-10-08)

All three targets have Lite and Plus candidates: 2.0.2 on 26.2/26.3 and 2.1.1 on 26.1.2. Current source/release/license comparisons for ten requested mods are pinned. Terminal state/click queues, Slayer spawn/dagger handling, Pet/commission observations and API retry behavior were repaired. New gameplay validation remains pending; existing canonical mining quantities are unchanged. See [scope, provenance and remaining work](https://github.com/rot-tools/Rot-Client/blob/development/docs/UPSTREAM_REFRESH_2026-10-08.md).


## 26.3 market candidate (2026-10-08)

2.0.5 adds rarity/reforge filters and bounded NBT upgrade comparisons to both editions.
Plus alone has Trading Setup (`/rot markettrading`), live-Purse percentage/retained cash,
per-trade/recorded-total budgets, opt-in AH BIN and Bazaar order/offer flows, persistent
uncertain intents and observed known-cost gross profit before sales tax. Defaults are off
and zero budgets. Pins/checked watches authorize targets. Unknown identity, menus, price,
funds, context and manipulation-risk references prevent a purchase. Esc or the stop command
halts trading. No runtime transaction is claimed from source fixtures or automated tests.

Local validation: 2,513 shared + 275 Plus tests, dual build and both edition verifiers pass.
See [behavior, limits and controlled checklist](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/MARKET_TRADING_2026-10-08.md).

## 26.3 dashboard and map candidate (2026-10-08)

Display categories share Display & Interface, and module/HUD drawers have local settings search.
Current Session explains active time, estimated value and tracker selection; source filters change
only the full-width item lists. Plus corrects signed map coordinates, stale calibration and ambiguous
party-marker identities. See [[Session Stats]] and the [manual checklist](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/DASHBOARD_DUNGEON_2026-10-08.md).
Full dungeon audit and conditional Minister boss timings remain open.

Roster follow-up adapts Odin BSD tab grammar with retained attribution. Rank/class-level tokens and party-chat narratives cannot become dungeon teammates.

## F7 nominal timer follow-up

2.0.7 corrects tick durations and independent countdowns: Storm Pad/Lightning/PY coexist, Storm death/Core opening clear old entries, duplicates cannot extend deadlines and context loss resets them. Times marked ~ are nominal wall-clock estimates; current conditional boss speeds remain unverified. See the [F7 checklist](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/DUNGEON_TIMERS_2026-10-08.md).

Pad/Goldor nominal cycles remain anchored until phase change. Odin/Noamm/Blade/SkyHanni behavior comparisons are documented; PY values differ and require runtime evidence.

## Current dungeon scan / solver checkpoint

See [[Dungeon Scans]] for bounded scans, server-confirmed Simon, verified TP Maze evidence and the controlled playtest list. Previous checkpoints remain historical records.
