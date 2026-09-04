# Install

**Requires** Minecraft `26.2`, Java `25`, [Fabric Loader](https://fabricmc.net/use/) `0.19.3` or newer, and [Fabric API](https://modrinth.com/mod/fabric-api) `0.155.2+26.2`. [Mod Menu](https://modrinth.com/mod/modmenu) is optional.

## Testers

See [[Playtest]]. You do not need to compile.

## From a playtest JAR

1. Open [Latest playtest](https://github.com/rot-tools/Rot-Client/releases/tag/playtest).
2. Download `RotClient-2.0.1+mc26.2.jar` only. Skip `-sources.jar`.
3. Copy it into the instance `mods/` folder.
4. Keep exactly one Rot Client JAR. Remove any MiningTracker JAR.

## From source

1. Clone [rot-tools/Rot-Client](https://github.com/rot-tools/Rot-Client) and check out `development`.
2. Build with the wrapper: `.\gradlew.bat build`
3. Copy only `RotClient-2.0.1+mc26.2.jar` from `build/libs/` into `mods/`.

Rot Tools can migrate supported legacy MiningTracker config on first launch. Back up the instance first. Never commit runtime config or session files.

Java 25 is required. The Gradle wrapper provisions the toolchain even if `JAVA_HOME` points elsewhere.
