# Install

Use Java 25, a Fabric Loader for your Minecraft version, and the matching Fabric API. [Mod Menu](https://modrinth.com/mod/modmenu) is optional. Download the JAR from [[Playtest]] for the **exact** Minecraft version in your instance. Do not rename a JAR for another version.

| Minecraft | Lite | Plus | Fabric API used in test instance |
| --- | --- | --- | --- |
| 26.1.2 | `RotClient-2.1.1+mc26.1.2.jar` | `RotClientPlus-2.1.1+mc26.1.2.jar` | `0.155.3+26.1.2` |
| 26.2 | `RotClient-2.0.2+mc26.2.jar` | `RotClientPlus-2.0.2+mc26.2.jar` | `0.155.2+26.2` |
| 26.3 | `RotClient-2.0.3+mc26.3.jar` | `RotClientPlus-2.0.3+mc26.3.jar` | `0.160.5+26.3` |

Active maintenance covers **26.3 Lite and Plus only**. Older rows are retained
downloads; their source branches are not receiving automatic backports.

1. Back up the instance and remove any legacy MiningTracker JAR.
2. Download the correct playable JAR and check it against the release's `SHA256SUMS.txt`. Skip source and development JARs.
3. Put it in the instance `mods/` folder. Lite and Plus cannot be active together; disable one in Prism if both files are present.
4. Start the instance and open the dashboard with **Right Shift** or `/rot`.

Supported legacy MiningTracker configuration can be migrated on first launch. Do not copy private runtime configuration or session files into the source repository.

To build from source, check out `release/26.1.2`, `development`, or `port/26.3` for the corresponding Minecraft target, then run `.\gradlew.bat clean build` with Java 25.
