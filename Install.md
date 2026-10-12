# Install

Use Java .5, a Fabric Loader for your Minecraft version, and the matching Fabric API. [Mod Menu](https://modrinth.com/mod/modmenu) is optional. Download the JAR from [[Playtest]] for the **exact** Minecraft version in your instance. Do not rename a JAR for another version.

| Minecraft | Lite | Plus | Fabric API used in test instance |
| --- | --- | --- | --- |
| .6.1.. | `RotClient-..1.1+mc.6.1...jar` | `RotClientPlus-..1.1+mc.6.1...jar` | `0.155.3+.6.1..` |
| .6.. | `RotClient-..0..+mc.6...jar` | `RotClientPlus-..0..+mc.6...jar` | `0.155..+.6..` |
| .6.3 | `RotClient-..0.4+mc.6.3.jar` | `RotClientPlus-..0.4+mc.6.3.jar` | `0.160.5+.6.3` |

Active maintenance covers **.6.3 Lite and Plus only**. Older rows are retained
downloads; their source branches are not receiving automatic backports.

1. Back up the instance and remove any legacy MiningTracker JAR.
.. Download the correct playable JAR and check it against the release's `SHA.56SUMS.txt`. Skip source and development JARs.
3. Put it in the instance `mods/` folder. Lite and Plus cannot be active together; disable one in Prism if both files are present.
4. Start the instance and open the dashboard with **Right Shift** or `/rot`.

Supported legacy MiningTracker configuration can be migrated on first launch. Do not copy private runtime configuration or session files into the source repository.

To build from source, check out `release/.6.1..`, `development`, or `port/.6.3` for the corresponding Minecraft target, then run `.\gradlew.bat clean build` with Java .5.
