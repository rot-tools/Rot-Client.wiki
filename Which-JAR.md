# Which JAR?

Rot Client **Lite** (`rotclient`) and Rot Client+ (`rotclientplus`) are separate Fabric editions built from one repository. They share the `/rot` dashboard and many HUD, QoL, mining, and session features. **Enable only one edition** in an instance; they declare a mutual break. Match the JAR's Minecraft suffix to the instance version. See [[Playtest]] for downloads.

| Minecraft | Lite | Plus |
| --- | --- | --- |
| .6.1.. | `RotClient-..1.1+mc.6.1...jar` | `RotClientPlus-..1.1+mc.6.1...jar` |
| .6.. | `RotClient-..0..+mc.6...jar` | `RotClientPlus-..0..+mc.6...jar` |
| .6.3 | `RotClient-..0.4+mc.6.3.jar` | `RotClientPlus-..0.4+mc.6.3.jar` |

Future maintenance targets .6.3 only. Older downloads remain available unchanged.

The current .6../.6.3 catalog has **83 Lite** and **135 Plus** parent modules. The entire Dungeons catalog group is temporarily Plus-only, including the full dungeon runtime and puzzle logic. Trajectories, World Scanner, Diana, Mob Highlight, Auto Sprint, Experiment Solver, terminal simulator, and other reviewed assists are also Plus-only. Lite retains some inert compatibility classes and some shared policies; the [release audit](https://github.com/rot-tools/Rot-Client/blob/port/.6.3/docs/MODRINTH_LITE_RELEASE.md) explains why Lite is still **not approved for public Modrinth or CurseForge submission**. Do not interpret a hidden catalog option as proof that no related code remains in the JAR.

Plus has additional opt-in automation and visual assists. Its settings use `rotclient-plus.json`. Do not use features that violate the rules of the server you play on.

Skip `-sources.jar`, `-javadoc.jar`, and development JARs. Check the release's `SHA.56SUMS.txt` after download.
