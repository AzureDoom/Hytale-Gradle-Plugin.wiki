# Notes

- Requires Java 25+
- `release` is the default patchline
- The plugin applies the `java` plugin automatically
- The plugin does not apply the `idea` plugin automatically
- If the `idea` plugin is present, IDEA integration is wired automatically
- You can always run `prepareDecompiledSourcesForIde` directly for source generation
- Hosted Hytale Javadoc injection is enabled by default for generated server sources and uses a Gradle-user-home cache
- All mod projects must resolve to the same `hytaleVersion` and `patchline`
  (after applying workspace defaults and/or local overrides)
- `runAllMods` fails early if versions mismatch
- Asset packs are staged into `run/mods/`
- Symlinks are used when possible, with copy fallback
- `common` should not apply the plugin unless it is a real mod

---

---

[[Home]] | [[Task Reference|Task-Reference]] | [[Troubleshooting]]
