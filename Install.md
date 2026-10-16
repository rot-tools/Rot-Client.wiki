# Install

The maintained **Minecraft 26.3** build requires **Java 25**, **Fabric Loader
0.19.5 or newer**, and **Fabric API 0.160.5+26.3**. Mod Menu is optional.
Older version downloads and requirements are retained in the
[repository version matrix](https://github.com/rot-tools/Rot-Client/blob/port/26.3/README.md).

1. Back up the instance and remove any legacy MiningTracker JAR.
2. Download the matching playable Lite or Plus JAR from [[Playtest]]. Verify
   its release checksum. Do not select sources or development JARs.
3. Put it in the instance's `minecraft/mods/` directory. If both editions are
   present in Prism, disable one; they cannot load together.
4. Relaunch Minecraft and open `/rot` or press Right Shift.

Current filenames are `RotClient-2.0.11+mc26.3.jar` and
`RotClientPlus-2.0.11+mc26.3.jar`. Do not rename a JAR to another game version.
Only 26.3 receives ongoing maintenance. Historical 26.1.2/26.2 installations
are left unchanged.

To build the maintained version, check out `port/26.3` and run
`.\gradlew.bat clean build` using Java 25. Supported legacy configuration can
migrate on first launch; do not publish runtime configuration or session data.
