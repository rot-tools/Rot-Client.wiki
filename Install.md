# Install

**Requires** Minecraft `26.2`, Java `25`, [Fabric Loader](https://fabricmc.net/use/) `0.19.3` or newer, and [Fabric API](https://modrinth.com/mod/fabric-api) `0.155.2+26.2`. [Mod Menu](https://modrinth.com/mod/modmenu) is optional.

Pick **one** edition. See [[Which JAR]]. Both files can sit in `mods/`; enable only one. They `breaks` each other if both load. Skip `-sources.jar`. Remove any legacy MiningTracker JAR.

| File | What it is |
| --- | --- |
| `RotClient-2.0.1+mc26.2.jar` | **Rot Client** — HUD and QoL. No automation bytecode. |
| `RotClientPlus-2.0.1+mc26.2.jar` | **Rot Client+** — same client plus opt-in automation. |

## Testers

See [[Playtest]]. You do not need to compile.

## From a playtest JAR

1. Open [Latest playtest](https://github.com/rot-tools/Rot-Client/releases/tag/playtest).
2. Download the edition you want. Skip `-sources.jar`. Check `SHA256SUMS.txt` if you want.
3. Copy it into the instance `mods/` folder.
4. Enable only one Rot Tools JAR. Remove any MiningTracker JAR.

## From source

1. Clone [rot-tools/Rot-Client](https://github.com/rot-tools/Rot-Client) and check out `development`.
2. Build with the wrapper: `.\gradlew.bat build`
3. Copy `RotClient-2.0.1+mc26.2.jar` and/or `RotClientPlus-2.0.1+mc26.2.jar` from `build/libs/` into `mods/`. Enable only one.

Rot Tools can migrate supported legacy MiningTracker config on first launch. Back up the instance first. Never commit runtime config or session files.

Java 25 is required. The Gradle wrapper provisions the toolchain even if `JAVA_HOME` points elsewhere.
