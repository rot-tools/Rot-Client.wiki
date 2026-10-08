# Which JAR?

Rot Client **Lite** (`rotclient`) and Rot Client+ (`rotclientplus`) are separate Fabric editions built from one repository. They share the `/rot` dashboard and many HUD, QoL, mining, and session features. **Enable only one edition** in an instance; they declare a mutual break. Match the JAR's Minecraft suffix to the instance version. See [[Playtest]] for downloads.

| Minecraft | Lite | Plus |
| --- | --- | --- |
| 26.1.2 | `RotClient-2.1.1+mc26.1.2.jar` | `RotClientPlus-2.1.1+mc26.1.2.jar` |
| 26.2 | `RotClient-2.0.2+mc26.2.jar` | `RotClientPlus-2.0.2+mc26.2.jar` |
| 26.3 | `RotClient-2.0.3+mc26.3.jar` | `RotClientPlus-2.0.3+mc26.3.jar` |

Future maintenance targets 26.3 only. Older downloads remain available unchanged.

The current 26.2/26.3 catalog has **83 Lite** and **135 Plus** parent modules. The entire Dungeons catalog group is temporarily Plus-only, including the full dungeon runtime and puzzle logic. Trajectories, World Scanner, Diana, Mob Highlight, Auto Sprint, Experiment Solver, terminal simulator, and other reviewed assists are also Plus-only. Lite retains some inert compatibility classes and some shared policies; the [release audit](https://github.com/rot-tools/Rot-Client/blob/development/docs/MODRINTH_LITE_RELEASE.md) explains why Lite is still **not approved for public Modrinth or CurseForge submission**. Do not interpret a hidden catalog option as proof that no related code remains in the JAR.

Plus has additional opt-in automation and visual assists. Its settings use `rotclient-plus.json`. Do not use features that violate the rules of the server you play on.

Skip `-sources.jar`, `-javadoc.jar`, and development JARs. Check the release's `SHA256SUMS.txt` after download.
