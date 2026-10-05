# Dependency Flow

The plugin adds several dependency configurations. Each one feeds compilation, IDE source decompilation, and/or local server runs.

## Compilation

```
vineServerJar ────────┐
vineCompileOnly ──────┤
optionalDependency ───┼──> compileOnly ────> compileClasspath
hytale-assets.jar ────┘

vineImplementation ───┐
requiredDependency ───┼──> implementation ─> compile + runtime classpath
hytaleBundledRuntime ─┘
```

| Configuration | Purpose |
|---|---|
| `vineServerJar` | The Hytale server API. Defaults to `com.hypixel.hytale:Server:<hytaleVersion>` when `hytaleVersion` is set. Compile-only. |
| `vineCompileOnly` | Compile-only dependencies that should also get decompiled sources in the IDE. |
| `vineImplementation` | Implementation dependencies that get decompiled sources and are staged into local runs. |
| `requiredDependency` | Added to `implementation`. On the decompile classpath, but not decompiled itself. |
| `optionalDependency` | Added to `compileOnly`. On the decompile classpath, but not decompiled itself. |
| `vineDecompileTargets` | Dependencies you only want decompiled for source attachment. Not added to any classpath. |
| `vineMod` | Other mod jars to drop into `run/mods` for local runs. |
| `hytaleBundledRuntime` | Defaults to `com.azuredoom.hytale:hytale-asset-editor-runtime`. Its contents are merged into your mod jar unless `bundleAssetEditorRuntime = false`. |

## Decompilation (IDE sources)

```
vineServerJar ─────────────────────────────> decompileServerJar (com/hypixel/hytale only)
                                                  └─> server Javadocs injected

vineDecompileTargets ─┐
vineCompileOnly ──────┼──> each declared dependency is decompiled individually
vineImplementation ───┘

vineDecompileTargets ─┐
vineCompileOnly ──────┤
vineImplementation ───┼──> vineDependencyJars ──> decompile classpath
requiredDependency ───┤
optionalDependency ───┘
```

* Decompilation uses Vineflower.
* Dependencies to be decompiled must use full `group:name:version` coordinates, or the build fails.
* Decompiled sources jars are installed into the plugin's generated local Maven/Ivy repos so your IDE attaches them automatically.
* Results are cached globally per version, so they're reused across projects.

## Local Runs

```
vineMod ────────────> vineModJars ────────────> copied into run/mods
vineImplementation ─> vineImplementationJars ─> plugin jars: copied into run/mods + runtime classpath
                                                libraries:   runtime classpath only
```

`vineImplementation` jars are staged by `prepareRunServer` into `build/hytale-vine-runtime/classpath` and added to the `runServer` classpath.

## Assets in IDEs

The plugin packages the resolved Hytale `Assets.zip` into a dedicated `hytale-assets.jar` (`build/generated-ide-binaries/assets/`) and adds it to `compileOnly` as a file dependency. The built jar is also cached globally in `~/.gradle/caches/hytale-assets/`.

This means:

* assets appear as a **separate `hytale-assets` entry** under External Libraries in IntelliJ
* you can browse game assets independently of server classes in the library tree
* the server library stays clean, with no asset entries embedded in it
* assets are not included in your final mod jar

If `hytaleHomeOverride` points to a local Hytale install, `Assets.zip` is read from there instead of being downloaded.

To skip the large IDE assets jar, set either of these:

```groovy
hytale {
    generateAssetsBinary = false
}
```

```properties
# gradle.properties
hytools.generate.assets.binary=false
```

`Assets.zip` is still resolved for local runs either way.

---

[[Home]] | [[Task Reference|Task-Reference]] | [[Troubleshooting]]