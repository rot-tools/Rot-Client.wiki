# Playtest

Testers download a ready JAR. You do not need Git or Gradle.

Each green push to `development` replaces the [playtest](https://github.com/rot-tools/Rot-Client/releases/tag/playtest) pre-release.

1. Open [Latest playtest](https://github.com/rot-tools/Rot-Client/releases/tag/playtest).
2. Download `RotClient-2.0.1+mc26.2.jar`. Skip `-sources.jar`.
3. Put it in `mods/`. One Rot Client JAR only.

The same JAR is attached as artifact `RotClient-playable` on the matching green [Build](https://github.com/rot-tools/Rot-Client/actions/workflows/build.yml) run if you need a specific commit.

A green build proves packaging. It does not prove every in-game option is runtime-complete. Report playtest findings in [Discord](https://discord.gg/8UpMfvZugq) or [Discussions](https://github.com/rot-tools/Rot-Client/discussions).
