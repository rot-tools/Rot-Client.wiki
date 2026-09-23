# Playtest downloads

| Minecraft | GitHub pre-release | Editions | Validation |
| --- | --- | --- | --- |
| 26.1.2 | [playtest-26.1.2](https://github.com/rot-tools/Rot-Client/releases/tag/playtest-26.1.2) | Lite only | Automated build and edition checks passed; Minecraft gameplay test pending. |
| 26.2 | [playtest](https://github.com/rot-tools/Rot-Client/releases/tag/playtest) | Lite and Plus | Automated build and edition checks passed; current edition split needs separate gameplay testing. |
| 26.3 | [playtest-26.3](https://github.com/rot-tools/Rot-Client/releases/tag/playtest-26.3) | Lite and Plus | Automated build, edition checks, and startup smoke tests passed; in-world gameplay test pending. |

Each release includes playable JARs and `SHA256SUMS.txt`. Download **one edition for your exact Minecraft version**, verify its checksum, and enable only that edition in Prism. The rolling 26.2 `playtest` assets are replaced after green pushes to `development`; the version-specific releases have their own tags.

Please test startup, dashboard, old-profile migration, HUD controls, reconnect, restart, and any feature you use. Compare Plus-only controls with Lite's catalog. A green build is packaging evidence, not proof that all gameplay works or that Lite is ready for public Modrinth or CurseForge publication. Report findings in [Discussions](https://github.com/rot-tools/Rot-Client/discussions).
