# Workspace Tasks
Available only on the root project:
- `updateAllPluginManifests`
- `validateAllManifests`
- `stageAllModAssets`
- `runAllMods`
Example:
```bash
./gradlew updateAllPluginManifests
./gradlew validateAllManifests
./gradlew runAllMods
```

## Sharing Generated Sources

By default, every subproject that applies `com.azuredoom.hytale-tools` and runs `prepareDecompiledSourcesForIde` maintains its own copy of the generated decompiled-sources Maven/Ivy repos under its own `build/` folder. The more plugin projects in the workspace, the more that copy gets duplicated.

Set `generatedSourcesRepoDirectory` once on `hytaleWorkspace { }` to have every subproject share a single copy instead:

```gradle
// root build.gradle
hytaleWorkspace {
    generatedSourcesRepoDirectory = file("$rootDir/build/generated-sources-shared")
}
```

Every subproject applying `com.azuredoom.hytale-tools` picks this up automatically as its default. A subproject can still opt out and use its own location by setting `generatedSourcesRepoDirectory` directly in its own `hytaleTools { }` block, which takes precedence over the workspace-wide value.

Because the directory is shared, per-project `cleanHytaleGenerated` will not delete it. Use `cleanSharedHytaleGeneratedSourcesRepo` (with confirmation) on a project using the shared directory when you need to clear it out.