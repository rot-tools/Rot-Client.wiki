# Which JAR?

Rot Client Lite (`rotclient`) and Rot Client+ (`rotclientplus`) share the `/rot`
dashboard and core HUD/QoL/mining/session code. **Enable only one edition**;
each declares incompatibility with the other. Match the Minecraft suffix.

| Minecraft | Lite | Plus |
| --- | --- | --- |
| 26.1.2 (historical) | `RotClient-2.1.1+mc26.1.2.jar` | `RotClientPlus-2.1.1+mc26.1.2.jar` |
| 26.2 (historical) | `RotClient-2.0.2+mc26.2.jar` | `RotClientPlus-2.0.2+mc26.2.jar` |
| 26.3 (maintained) | `RotClient-2.0.10+mc26.3.jar` | `RotClientPlus-2.0.10+mc26.3.jar` |

Current catalogs: **83 Lite / 135 Plus** parents. The complete dungeon group,
runtime, puzzle/data implementations and new Simon/TP/map-cache/scan policies
remain Plus-only. Lite keeps inert compatibility hooks. Automation remains
opt-in, with Plus settings in `rotclient-plus.json`.

Public Lite release review remains open. Passing archive checks does not
establish all gameplay or server-rule approval. See the
[release audit](https://github.com/rot-tools/Rot-Client/blob/port/26.3/docs/MODRINTH_LITE_RELEASE.md).

Download from [[Playtest]], skip sources/dev JARs and verify `SHA256SUMS.txt`.
