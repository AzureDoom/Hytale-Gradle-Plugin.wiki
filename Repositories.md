# Repositories

The plugin automatically adds these repositories:

- Maven Central
- Hytale Server Release
- Hytale Server Pre-Release
- Hytale Modding Maven
- Hytale-Mods.info Maven
- PlaceholderAPI
- CurseMaven
- AzureDoom Maven
- Modtale (exclusive Ivy content for group `modtale`)

You do not need to declare them manually.

> **Note on patchlines:**
> Both Hytale server repos are registered, but `com.hypixel.hytale` artifacts are only served by the repo matching the configured `patchline`. The other repo is restricted with `excludeGroup('com.hypixel.hytale')` so dynamic selectors like `0.+` never cross patchlines. Other artifacts that happen to live in either repo are unaffected.

---

[[Home]] | [[Task Reference|Task-Reference]] | [[Troubleshooting]]
