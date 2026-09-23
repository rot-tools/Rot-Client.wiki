# Contributing

Source is at [rot-tools/Rot-Client](https://github.com/rot-tools/Rot-Client). Keep changes for each Minecraft target on the matching branch.

| Branch | Purpose |
| --- | --- |
| `development` | Minecraft 26.2 integration; publishes the rolling Lite/Plus playtest |
| `release/26.1.2` | Minecraft 26.1.2 Lite playtest |
| `port/26.3` | Minecraft 26.3 Lite/Plus playtest |
| `main` | Stable, runtime-tested releases only |

Open a pull request into the branch for the intended Minecraft target. Keep version-specific code changes out of other target branches. See [branching guide](https://github.com/rot-tools/Rot-Client/blob/development/docs/BRANCHING.md).

Build with Java 25 and the Gradle wrapper. Run shared and Plus tests where that edition exists, client compilation, `git diff --check`, and `clean build`. A green build does not replace separate in-game testing. Never commit tokens, local runtime configs, or personal paths.
