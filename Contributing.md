# Contributing

Public development is [rot-tools/Rot-Client](https://github.com/rot-tools/Rot-Client).

| Branch | Purpose |
| --- | --- |
| `development` | Integration. Feature work merges here. Both playtest JARs publish from here. |
| `main` | Stable, tested releases only |
| `feature/<name>` / `fix/<name>` | One task, branched from `development` |

Do not land feature work on `main`. Open pull requests **into `development`**.

See [docs/BRANCHING.md](https://github.com/rot-tools/Rot-Client/blob/development/docs/BRANCHING.md) and [CONTRIBUTING.md](https://github.com/rot-tools/Rot-Client/blob/development/CONTRIBUTING.md).

Java 25, Fabric Loader `0.19.3`, Fabric API `0.155.2+26.2`. Use the Gradle wrapper.

```powershell
.\gradlew.bat test testPlus --rerun-tasks --console=plain
.\gradlew.bat compileClientJava compilePlusJava compilePlusClientJava --console=plain
git diff --check
.\gradlew.bat clean build --console=plain
```

A green build is not in-game proof. Do not commit tokens, `rotclient-dev.local.json`, or personal machine paths.
